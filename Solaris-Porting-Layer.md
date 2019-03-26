`spl-generic.c`：kernel module的定义部分，包括了初始化和清理代码

初始化：
* random: 随机数生成器。依次尝试使用内核提供的`get_random_bytes`、jiffies和预设值为每个CPU初始化随机种子。
* kvmem
    * kmem：用于track kmem分配，便于开发和调试时发现和处理内存泄漏
    * vmem：啥也没干
* mutex：啥也没干
* rw：啥也没干
* tsd：thread specific data。实现是哈希表。在`spl-tsd.c`中。
* taskq：task queue。创建了`taskq_tsd`以及三个任务队列system, delay和dynamic。在`spl-taskq.c`中。
    * system：Global system-wide dynamic task queue available for all consumers
    * delay：Global dynamic task queue for long delay
    * dynamic：Private dedicated taskq for creating new taskq threads on demand.
* kmem_cache
* vn：vnode。建了两个缓存：`vn_cache`和`vn_file_cache`。定义在`spl-vnode.c`中。
* proc：procfs的初始化。
* kstat
* zlib：数据压缩？


## 提供的符号

```
// 原子自旋锁
module/spl/spl-atomic.c:EXPORT_SYMBOL(atomic32_lock);
module/spl/spl-atomic.c:EXPORT_SYMBOL(atomic64_lock);
// 条件变量
module/spl/spl-condvar.c:EXPORT_SYMBOL(__cv_init);
module/spl/spl-condvar.c:EXPORT_SYMBOL(__cv_destroy);
module/spl/spl-condvar.c:EXPORT_SYMBOL(__cv_wait);
module/spl/spl-condvar.c:EXPORT_SYMBOL(__cv_wait_io);
module/spl/spl-condvar.c:EXPORT_SYMBOL(__cv_wait_sig);
module/spl/spl-condvar.c:EXPORT_SYMBOL(__cv_timedwait);
module/spl/spl-condvar.c:EXPORT_SYMBOL(__cv_timedwait_io);
module/spl/spl-condvar.c:EXPORT_SYMBOL(__cv_timedwait_sig);
module/spl/spl-condvar.c:EXPORT_SYMBOL(cv_timedwait_hires);
module/spl/spl-condvar.c:EXPORT_SYMBOL(cv_timedwait_sig_hires);
module/spl/spl-condvar.c:EXPORT_SYMBOL(__cv_signal);
module/spl/spl-condvar.c:EXPORT_SYMBOL(__cv_broadcast);
// credentials
module/spl/spl-cred.c:EXPORT_SYMBOL(crhold);
module/spl/spl-cred.c:EXPORT_SYMBOL(crfree);
module/spl/spl-cred.c:EXPORT_SYMBOL(crgetuid);
module/spl/spl-cred.c:EXPORT_SYMBOL(crgetruid);
module/spl/spl-cred.c:EXPORT_SYMBOL(crgetsuid);
module/spl/spl-cred.c:EXPORT_SYMBOL(crgetfsuid);
module/spl/spl-cred.c:EXPORT_SYMBOL(crgetgid);
module/spl/spl-cred.c:EXPORT_SYMBOL(crgetrgid);
module/spl/spl-cred.c:EXPORT_SYMBOL(crgetsgid);
module/spl/spl-cred.c:EXPORT_SYMBOL(crgetfsgid);
module/spl/spl-cred.c:EXPORT_SYMBOL(crgetngroups);
module/spl/spl-cred.c:EXPORT_SYMBOL(crgetgroups);
module/spl/spl-cred.c:EXPORT_SYMBOL(groupmember);
// 错误处理
module/spl/spl-err.c:EXPORT_SYMBOL(spl_dumpstack);
module/spl/spl-err.c:EXPORT_SYMBOL(spl_panic);
module/spl/spl-err.c:EXPORT_SYMBOL(vcmn_err);
module/spl/spl-err.c:EXPORT_SYMBOL(cmn_err);
// 一般信息和功能
module/spl/spl-generic.c:EXPORT_SYMBOL(spl_version);
module/spl/spl-generic.c:EXPORT_SYMBOL(spl_hostid);
module/spl/spl-generic.c:EXPORT_SYMBOL(p0);
module/spl/spl-generic.c:EXPORT_SYMBOL(random_get_pseudo_bytes);
module/spl/spl-generic.c:EXPORT_SYMBOL(__udivdi3);
module/spl/spl-generic.c:EXPORT_SYMBOL(__divdi3);
module/spl/spl-generic.c:EXPORT_SYMBOL(__umoddi3);
module/spl/spl-generic.c:EXPORT_SYMBOL(__udivmoddi4);
module/spl/spl-generic.c:EXPORT_SYMBOL(__divmoddi4);
module/spl/spl-generic.c:EXPORT_SYMBOL(__aeabi_uldivmod);
module/spl/spl-generic.c:EXPORT_SYMBOL(__aeabi_ldivmod);
// for Solaris DDI (https://docs.oracle.com/cd/E19253-01/816-5180/ddi-strtol-9f/index.html)
// string parsing
module/spl/spl-generic.c:EXPORT_SYMBOL(ddi_strtoul);
module/spl/spl-generic.c:EXPORT_SYMBOL(ddi_strtol);
module/spl/spl-generic.c:EXPORT_SYMBOL(ddi_strtoll);
module/spl/spl-generic.c:EXPORT_SYMBOL(ddi_strtoull);
// 用户空间和内核空间数据拷贝
module/spl/spl-generic.c:EXPORT_SYMBOL(ddi_copyin);
module/spl/spl-generic.c:EXPORT_SYMBOL(ddi_copyout);
// 
module/spl/spl-generic.c:EXPORT_SYMBOL(zone_get_hostid);
// object caching (https://docs.oracle.com/cd/E19683-01/817-0720/6mggibef5/index.html)
module/spl/spl-kmem-cache.c:EXPORT_SYMBOL(spl_kmem_cache_expire);
module/spl/spl-kmem-cache.c:EXPORT_SYMBOL(spl_kmem_cache_create);
module/spl/spl-kmem-cache.c:EXPORT_SYMBOL(spl_kmem_cache_set_move);
module/spl/spl-kmem-cache.c:EXPORT_SYMBOL(spl_kmem_cache_destroy);
module/spl/spl-kmem-cache.c:EXPORT_SYMBOL(spl_kmem_cache_alloc);
module/spl/spl-kmem-cache.c:EXPORT_SYMBOL(spl_kmem_cache_free);
module/spl/spl-kmem-cache.c:EXPORT_SYMBOL(spl_kmem_cache_reap_now);
module/spl/spl-kmem-cache.c:EXPORT_SYMBOL(spl_kmem_reap);
// 
module/spl/spl-kmem.c:EXPORT_SYMBOL(spl_kmem_alloc_warn);
module/spl/spl-kmem.c:EXPORT_SYMBOL(spl_kmem_alloc_max);
module/spl/spl-kmem.c:EXPORT_SYMBOL(kmem_debugging);
module/spl/spl-kmem.c:EXPORT_SYMBOL(kmem_vasprintf);
module/spl/spl-kmem.c:EXPORT_SYMBOL(kmem_asprintf);
module/spl/spl-kmem.c:EXPORT_SYMBOL(strdup);
module/spl/spl-kmem.c:EXPORT_SYMBOL(strfree);
module/spl/spl-kmem.c:EXPORT_SYMBOL(kmem_alloc_used);
module/spl/spl-kmem.c:EXPORT_SYMBOL(kmem_alloc_max);
module/spl/spl-kmem.c:EXPORT_SYMBOL(spl_kmem_alloc);
module/spl/spl-kmem.c:EXPORT_SYMBOL(spl_kmem_zalloc);
module/spl/spl-kmem.c:EXPORT_SYMBOL(spl_kmem_free);

module/spl/spl-kobj.c:EXPORT_SYMBOL(kobj_open_file);
module/spl/spl-kobj.c:EXPORT_SYMBOL(kobj_close_file);
module/spl/spl-kobj.c:EXPORT_SYMBOL(kobj_read_file);
module/spl/spl-kobj.c:EXPORT_SYMBOL(kobj_get_filesize);
// https://docs.oracle.com/cd/E19253-01/816-5180/6mbbf02cq/index.html
module/spl/spl-kstat.c:EXPORT_SYMBOL(kstat_waitq_enter);
module/spl/spl-kstat.c:EXPORT_SYMBOL(kstat_waitq_exit);
module/spl/spl-kstat.c:EXPORT_SYMBOL(kstat_runq_enter);
module/spl/spl-kstat.c:EXPORT_SYMBOL(kstat_runq_exit);
module/spl/spl-kstat.c:EXPORT_SYMBOL(__kstat_set_raw_ops);
module/spl/spl-kstat.c:EXPORT_SYMBOL(__kstat_create);
module/spl/spl-kstat.c:EXPORT_SYMBOL(__kstat_install);
module/spl/spl-kstat.c:EXPORT_SYMBOL(__kstat_delete);
// reader/writer lock
module/spl/spl-rwlock.c:EXPORT_SYMBOL(rwsem_tryupgrade);
// task queue
module/spl/spl-taskq.c:EXPORT_SYMBOL(system_taskq);
module/spl/spl-taskq.c:EXPORT_SYMBOL(system_delay_taskq);
module/spl/spl-taskq.c:EXPORT_SYMBOL(taskq_wait_id);
module/spl/spl-taskq.c:EXPORT_SYMBOL(taskq_wait_outstanding);
module/spl/spl-taskq.c:EXPORT_SYMBOL(taskq_wait);
module/spl/spl-taskq.c:EXPORT_SYMBOL(taskq_member);
module/spl/spl-taskq.c:EXPORT_SYMBOL(taskq_cancel_id);
module/spl/spl-taskq.c:EXPORT_SYMBOL(taskq_dispatch);
module/spl/spl-taskq.c:EXPORT_SYMBOL(taskq_dispatch_delay);
module/spl/spl-taskq.c:EXPORT_SYMBOL(taskq_dispatch_ent);
module/spl/spl-taskq.c:EXPORT_SYMBOL(taskq_empty_ent);
module/spl/spl-taskq.c:EXPORT_SYMBOL(taskq_init_ent);
module/spl/spl-taskq.c:EXPORT_SYMBOL(taskq_create);
module/spl/spl-taskq.c:EXPORT_SYMBOL(taskq_destroy);
module/spl/spl-thread.c:EXPORT_SYMBOL(__thread_exit);
module/spl/spl-thread.c:EXPORT_SYMBOL(__thread_create);
module/spl/spl-thread.c:EXPORT_SYMBOL(spl_kthread_create);
// thread specific data
module/spl/spl-tsd.c:EXPORT_SYMBOL(tsd_set);
module/spl/spl-tsd.c:EXPORT_SYMBOL(tsd_get);
module/spl/spl-tsd.c:EXPORT_SYMBOL(tsd_get_by_thread);
module/spl/spl-tsd.c:EXPORT_SYMBOL(tsd_create);
module/spl/spl-tsd.c:EXPORT_SYMBOL(tsd_destroy);
module/spl/spl-tsd.c:EXPORT_SYMBOL(tsd_exit);
module/spl/spl-vmem.c:EXPORT_SYMBOL(heap_arena);
module/spl/spl-vmem.c:EXPORT_SYMBOL(zio_alloc_arena);
module/spl/spl-vmem.c:EXPORT_SYMBOL(zio_arena);
module/spl/spl-vmem.c:EXPORT_SYMBOL(vmem_size);
module/spl/spl-vmem.c:EXPORT_SYMBOL(spl_vmem_alloc);
module/spl/spl-vmem.c:EXPORT_SYMBOL(spl_vmem_zalloc);
module/spl/spl-vmem.c:EXPORT_SYMBOL(spl_vmem_free);
// Vnode
module/spl/spl-vnode.c:EXPORT_SYMBOL(rootdir);
module/spl/spl-vnode.c:EXPORT_SYMBOL(vn_mode_to_vtype);
module/spl/spl-vnode.c:EXPORT_SYMBOL(vn_vtype_to_mode);
module/spl/spl-vnode.c:EXPORT_SYMBOL(vn_alloc);
module/spl/spl-vnode.c:EXPORT_SYMBOL(vn_free);
module/spl/spl-vnode.c:EXPORT_SYMBOL(vn_open);
module/spl/spl-vnode.c:EXPORT_SYMBOL(vn_openat);
module/spl/spl-vnode.c:EXPORT_SYMBOL(vn_rdwr);
module/spl/spl-vnode.c:EXPORT_SYMBOL(vn_close);
module/spl/spl-vnode.c:EXPORT_SYMBOL(vn_seek);
module/spl/spl-vnode.c:EXPORT_SYMBOL(vn_getattr);
module/spl/spl-vnode.c:EXPORT_SYMBOL(vn_fsync);
module/spl/spl-vnode.c:EXPORT_SYMBOL(vn_space);
module/spl/spl-vnode.c:EXPORT_SYMBOL(getf);
module/spl/spl-vnode.c:EXPORT_SYMBOL(releasef);
module/spl/spl-vnode.c:EXPORT_SYMBOL(areleasef);
module/spl/spl-vnode.c:EXPORT_SYMBOL(vn_set_pwd);
// external data representation
module/spl/spl-xdr.c:EXPORT_SYMBOL(xdrmem_create);
// zlib compression
module/spl/spl-zlib.c:EXPORT_SYMBOL(z_compress_level);
module/spl/spl-zlib.c:EXPORT_SYMBOL(z_uncompress);
```

## procfs

* spl
  * taskq-all
  * taskq
  * kmem
    * slab
  * kstat

用sequential file提供的读写实现

## sysctl

* kernel
  * spl
    * version
    * hostid
    * kmem
      * kmem_used
      * kmem_max
      * slab_kmem_total
      * slab_kmem_alloc
      * slab_kmem_max
      * slab_vmem_total
      * slab_vmem_alloc
      * slab_vmem_max
    * kstat


## 用到的内核API

* procfs
* sysctl：`register_sysctl_table`、`unregister_sysctl_table`
```
module/spl/spl-proc.c:  spl_header = register_sysctl_table(spl_root);
module/spl/spl-proc.c:          unregister_sysctl_table(spl_header);
module/spl/spl-proc.c:  unregister_sysctl_table(spl_header);
```

