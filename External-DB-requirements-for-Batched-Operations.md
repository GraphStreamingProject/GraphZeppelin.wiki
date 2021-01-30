Naive impl: insert, periodically query all updates for each sketch, batch all of them, delete from DS
* Put
* Get
* Delete

Better impl: Insert and modify flushing algorithm to batch updates given some heurstic (e.g. all updates are for same sketch, depth of tree, etc)
* Put
* Low level access to `flush` (e.g. custom flush, flush hook)

Given a buffer tree with `B^e = 16`, buffer size `4096`, `n = 10^10` for naive, `n = 10^5` for better, naive runs roughly 10-100x slower.