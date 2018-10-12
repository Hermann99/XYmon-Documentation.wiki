## Examples of how to specify disk thresholds for Linux and Windows and using unused space 
### Linux
        DISK    *       90 95
        DISK    %^/data  90 95

### Windows
        DISK    *       90 95
        DISK    %^G     90 95

### Using free space for warning
        DISK    *       12000000U 10000000U                     # E: Warning =12GB     Critical = 10GB
        DISK    %^/data 12000000U 10000000U                     # E: Warning =12GB     Critical = 10GB
        DISK    %^E     12000000U 10000000U                     # E: Warning =12GB     Critical = 10GB
