***
### Key

✓ = well supported

~ = limited support

:x: = not supported

***

| **Discovery**   | Linux |  AIX  | Mac OS X | HP-UX | Solaris | Windows | FreeBSD NetBSD | x86 | other | notes |
| --------------- |:-----:|:-----:|:--------:|:-----:|:-------:|:-------:|:--------------:|:---:|:-----:|:-----:|
| PUs             |   ✓   |   ✓   |     ✓    |   ✓   |    ✓    |    ✓    |        ✓       | :x: |   ~   | x86 needs OS help for discovering PUs |
| NUMA nodes      |   ✓   |   ✓   |     ✓    |   ✓   |    ✓    |    ✓    |       :x:      |  ~  |  :x:  |  
| Packages        |   ✓   |  :x:  |     ✓    |  :x:  |    ✓    |    ✓    |       :x:      |  ✓  |  :x:  |
| Cores           |   ✓   |   ✓   |     ✓    |  :x:  |    ✓    |    ✓    |       :x:      |  ✓  |  :x:  |
| Caches          |   ✓   | L1/L2 |     ~    |  :x:  |   :x:   |    ✓    |       :x:      |  ✓  |  :x:  |
| Distance Groups |   ✓   |  :x:  |    :x:   |  :x:  |    ✓    |   :x:   |       :x:      | :x: |  :x:  |
| I/O             |   ✓   |   ~   |     ~    |   ~   |    ~    |   :x:   |       :x:      | :x: |   ~   | I/O locality only on Linux |