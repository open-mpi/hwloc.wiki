| **Discovery**   | Linux |  AIX  | Mac OS X | HP-UX | Solaris | Windows | FreeBSD NetBSD | x86 | other | notes |
| --------------- |:-----:|:-----:|:--------:|:-----:|:-------:|:-------:|:--------------:|:---:|:-----:|:-----:|
| PUs | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :x: | :wavy_dash: | x86 needs OS help for discovering PUs |
| NUMA nodes      | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :x: | :wavy_dash:  | :x: |  
| Packages        | :white_check_mark: |:x:| :white_check_mark: | :x: | :white_check_mark: | :white_check_mark: |  :x: | :white_check_mark: | :x: |
| Cores           | :white_check_mark: | :white_check_mark: | :white_check_mark: | :x: | :white_check_mark: | :white_check_mark: | :x: | :white_check_mark: | :x: |
| Caches          | :white_check_mark: | :wavy_dash: | :wavy_dash: | :x: | :x: | :white_check_mark: | :x: | :white_check_mark: | :x: |
| Distance Groups | :white_check_mark: | :x: | :x: | :x: | :white_check_mark: | :x: | :x: | :x: | :x: |
| I/O | :white_check_mark: | :wavy_dash: | :wavy_dash: | :wavy_dash: | :wavy_dash: | :x: | :wavy_dash: | :x: | :wavy_dash: | I/O locality only on Linux |

***

| **CPU Binding** | Linux | AIX | Mac OS X | HP-UX  | Solaris | Windows | FreeBSD | NetBSD |
|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|
| Get Current Process |
| Set Current Process |
| Get Another Process |
| Set Another Process |
| Get Current Thread | 
| Set Current Thread | 
| Set Another Thread |
| Get Another Thread |

***

| **Memory Binding** | Linux | AIX | Mac OS X | HP-UX  | Solaris | Windows | FreeBSD | NetBSD |
|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|
| Get Current Process |
| Set Current Process |
| Get Another Process |
| Set Another Process |
| Get Current Thread | 
| Set Current Thread | 
| Set Another Thread |
| Get Another Thread |

***

| **Getting current CPU location** | Linux | AIX | Windows | Other |
|:--:|:--:|:--:|:--:|:--:|
| Current Process | :white_check_mark: | :x: | :x: | :x: |
| Another Process | :white_check_mark: | :x: | :x: | :x: |
| Current Thread | :white_check_mark: | :white_check_mark: | :white_check_mark: | :x: |
