Here is a list of recommended ways to work-around API changes.

## Detecting the hwloc version

To detect whether your building against hwloc 2.0.0 or later:

```.c
#if HWLOC_API_VERSION >= 0x20000
...
#endif
```

## HWLOC_OBJ_CACHE replaced

```.c
HWLOC_OBJ_CACHE
```
Replace with HWLOC_OBJ_L1CACHE, ..., HWLOC_OBJ_L5CACHE, HWLOC_OBJ_L1ICACHE, ..., HWLOC_OBJ_L3ICACHE.
hwloc_get_cache_type_depth() is not really needed to disambiguate cache types anymore.
hwloc_obj_type_is_cache(), hwloc_obj_type_is_dcache() and hwloc_obj_type_is_icache() may be used to check whether a given type is a cache, data/unified cache or instruction cache.

## I/O and Misc children

I/O children are not in the main object children list anymore. They are in the list starting at obj->io_first_child and whose size if obj->io_arity.

Misc children are not in the main object children list anymore. They are in the list starting at obj->misc_first_child and whose size if obj->misc_arity.

### hwloc_topology_insert_misc_object_by_cpuset() and hwloc_topology_insert_misc_object_by_parent() replaced

hwloc_topology_insert_misc_object_by_cpuset() is replaced with hwloc_topology_alloc_group_object() and hwloc_topology_insert_group_object().

hwloc_topology_insert_misc_object_by_parent() is replaced with hwloc_topology_insert_misc_object()

```.c
hwloc_topology_set_fsroot();
```
Removed. The HWLOC_FSROOT environment variable is still supported for the same behavior.

```.c
hwloc_obj_type_sscanf();
```
Pass an union hwloc_obj_attr_u instead of specific attributes. And get back attributes from the union cache or group fields.

```.c
hwloc_topology_ignore_type(topology, type);
```
Superseded by hwloc_topology_set_type_filter(topology, type, HWLOC_TYPE_FILTER_KEEP_NONE);

```.c
hwloc_topology_ignore_type_keep_structure(topology, type);
```
Superseded by hwloc_topology_set_type_filter(topology, type, HWLOC_TYPE_FILTER_KEEP_STRUCTURE);

```.c
hwloc_topology_ignore_all_keep_structure(topology);
```
Superseded by hwloc_topology_set_all_types_filter(topology, HWLOC_TYPE_FILTER_KEEP_STRUCTURE);

```.c
HWLOC_TOPOLOGY_FLAG_ICACHES
```
Superseded by hwloc_topology_set_icache_types_filter(topology, HWLOC_TYPE_FILTER_KEEP_ALL);

```.c
HWLOC_TOPOLOGY_FLAG_WHOLE_IO
```
Superseded by hwloc_topology_set_icache_types_filter(topology, HWLOC_TYPE_FILTER_KEEP_ALL);

```.c
HWLOC_TOPOLOGY_FLAG_IO_DEVICES
HWLOC_TOPOLOGY_FLAG_IO_BRIDGES
```
Superseded by hwloc_topology_set_io_types_filter(topology, HWLOC_OBJ_BRIDGE, HWLOC_TYPE_FILTER_KEEP_IMPORTANT);

```.c
hwloc_fill_object_sets();
```
Renamed into hwloc_obj_add_children_sets().

```.c
hwloc_obj_snprintf();
```
Removed, long-deprecated by hwloc_obj_type_snprintf() and hwloc_obj_attr_snprintf()

```.c
hwloc_topology_ignore_type_keep_structure();
hwloc_topology_ignore_all_keep_structure();
```
The meaning has changed (only entire levels may be ignored, instead of single objects), the old behavior is not available anymore.

```.c
obj->online_cpuset
```
The field has been removed from hwloc_obj_t. Offline are simply listed in the complete_cpuset as previously.

```.c
hwloc_topology_set_custom();
hwloc_custom_insert_topology();
hwloc_custom_insert_group_object_by_parent();
```
```.sh
hwloc-assembler
hwloc-assembler-remote
```
The custom interface is not available anymore. Topologies always start with object with valid cpusets and nodesets.

```.c
HWLOC_MEMBIND_REPLICATE
```
Not available anymore (no supported operating system supports it).

```.c
obj->os_level
```
The object field has been removed.
