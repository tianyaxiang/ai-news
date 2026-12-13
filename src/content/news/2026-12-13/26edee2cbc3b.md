---
title: "We can do better than realloc"
originalUrl: "https://belkadan.com/blog/2026/12/realloc/"
date: "2026-12-12T19:18:59.000Z"
excerpt: true
---

> 本文为原文前 6,000 字符的节选翻译，完整内容请查看原文。

We can do better than realloc

Every time I think realloc might be the answer, I look up its behavior and shake my head. Baking the memcpy into the semantics is just so, so bad. - Doug Gregor

我们完全可以做得比 realloc 更好

每当我想到 realloc 可能是解决方案时，我查阅了它的行为，然后摇了摇头。将 memcpy 硬编码进语义中实在是太糟糕了。—— Doug Gregor

The C and POSIX standards define a few functions for managing heap-allocated memory. malloc, which allocates memory on the heap; calloc, which does an overflow-checking multiplication before allocating the memory and zeroes it out after; aligned_alloc (and posix_memalign), which guarantees the memory you get has a certain alignment instead of just trusting that malloc’s is good enough; free, which returns the memory to the heap. This is all you really need—well, actually, aligned_alloc and free are all you really need—but it leaves two possibilities on the table: you asked for too much memory; you asked for too little memory.

C 和 POSIX 标准定义了一些用于管理堆分配内存的函数。malloc 用于在堆上分配内存；calloc 在分配内存前进行溢出检查乘法，并在分配后将其清零；aligned_alloc（以及 posix_memalign）保证你获得的内存具有特定的对齐方式，而不是仅仅寄希望于 malloc 的默认对齐足够好；free 则将内存归还给堆。这些就是你真正需要的一切——好吧，实际上，aligned_alloc 和 free 才是你真正需要的——但这留下了两种可能性：你申请了过多的内存，或者你申请了过少的内存。

To address this, C and POSIX also specify one additional function: realloc, which acts like malloc+memcpy+free, except sometimes it can just expand (or shrink) your original allocation in-place. Hooray, optimization! realloc does have a number of problems, several around various edge cases: what happens when you pass 0 as the new length? (does the caller have to free the result afterwards or not?) what happens when allocation fails? what happens if you pass NULL? (okay, this one actually has a reasonable answer, it just behaves like malloc then).

为了解决这个问题，C 和 POSIX 还指定了一个额外的函数：realloc。它的作用类似于 malloc+memcpy+free，只是有时它可以直接在原地扩展（或收缩）你原有的分配。万岁，优化！realloc 确实存在许多问题，其中一些围绕着各种边界情况：当你传入 0 作为新长度时会发生什么？（调用者之后是否必须释放结果？）当分配失败时会发生什么？如果你传入 NULL 会发生什么？（好吧，这个问题其实有一个合理的答案，它此时的行为就像 malloc 一样）。

But the bigger problem is that if you wanted to use malloc+memcpy+free, you could have just done that, likely with greater knowledge of how much you actually want to memcpy. The reason people want to use realloc is because of that optimization path, where the allocation is updated in-place. And that is a useful optimization in a lot of cases! This post was prompted by me griping about Rust’s recently-stabilized Allocator API and someone else asking “what’s wrong with realloc?”

但更大的问题在于，如果你想使用 malloc+memcpy+free，你完全可以自己实现，而且你可能更清楚自己到底需要 memcpy 多少数据。人们想要使用 realloc 的原因正是因为那个原地更新分配的优化路径。在很多情况下，这确实是一个有用的优化！这篇文章的起因是我对 Rust 最近稳定的 Allocator API 发牢骚，而另一个人问我：“realloc 有什么问题？”

When resizing a vector (Rust Vec, Swift Array, Zig ArrayList), realloc’s behavior is pretty close to ideal. But that isn’t always true; as a simple example, expanding a hashtable requires moving the items around to the positions appropriate for the new table size. In this case, the “memcpy” part of the realloc slow path is wasted work! Not only are some of the entries in the hashtable unoccupied, but if you already have an in-place post-realloc adjustment algorithm available, it works just as well as a cross-allocation adjustment algorithm.

当调整向量（如 Rust 的 Vec、Swift 的 Array、Zig 的 ArrayList）大小时，realloc 的行为非常接近理想状态。但这并非总是如此；举个简单的例子，扩展哈希表需要将条目移动到适合新表大小的位置。在这种情况下，realloc 慢速路径中的“memcpy”部分就是浪费工作！哈希表中不仅有些条目是空闲的，而且如果你已经有了原地调整算法，它与跨分配调整算法的效果是一样的。

The other consequence of realloc formally doing a new allocation is that…the contents of the allocation are no longer at the same address! Which wouldn’t matter so much except that pointers exist. Expanding an existing allocation would mean that existing objects would keep their addresses, and that means pointers to them don’t need to be updated or recreated.

realloc 在形式上执行新分配的另一个后果是……分配的内容不再位于相同的地址！如果指针不存在，这倒没什么大不了的。扩展现有的分配意味着现有对象将保留其地址，这意味着指向它们的指针不需要更新或重新创建。

For a C++ vector containing types that are non-trivial to move, reallocating the buffer in a new place requires that custom code be run to move the objects rather than memcpy. (The most common reason for this is that the object is self-referential, i.e. it has a pointer referring to something within its own bounds.) As is, realloc cannot be used with such types, dropping that fast path on the floor. Basically, by doing less, we can make stronger guarantees, which in turn makes the API suitable for a broader set of use cases.

对于包含非平凡移动类型的 C++ 向量，在新的位置重新分配缓冲区需要运行自定义代码来移动对象，而不是使用 memcpy。（最常见的原因是对象是自引用的，即它有一个指向其自身边界内某处的指针。）照目前的情况，realloc 无法用于此类类型，从而放弃了那条快速路径。基本上，通过做得更少，我们可以做出更强的保证，这反过来使 API 适用于更广泛的用例。

As I mentioned above, none of this is new. People have known that expand is a better API for a long time, and consequently a lot of them have done something about it! Windows_expand, mimalloc (Microsoft) mi_expand, jemalloc xallocx, Zig Allocator.resize. Unfortunately, it’s not in the C standard, though it was proposed back in 2004. It’s not in POSIX either, since there doesn’t quite seem to be a common interface for it. And it’s not in Rust’s Allocator API, though it may get added in the future.

正如我上面提到的，这些都不是什么新鲜事。人们早就知道 expand 是一个更好的 API，因此许多人已经采取了行动！例如 Windows_expand、微软的 mimalloc mi_expand、jemalloc 的 xallocx 以及 Zig 的 Allocator.resize。遗憾的是，它不在 C 标准中，尽管早在 2004 年就有人提出过。它也不在 POSIX 中，因为似乎没有一个通用的接口。它也不在 Rust 的 Allocator API 中，尽管未来可能会添加。