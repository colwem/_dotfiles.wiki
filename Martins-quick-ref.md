Quick reference of stuff Martin is always forgetting

### scp

```
scp [from] [to]
```
local file/directory is written as usual.  eg. `/path/to/resource`
Remote file/directory is written `user@host:/path/to/resource`

to copy directory you must use the `-r` flag

### cp

To copy directory use the `-r` flag

### symlinks
```
ln -s target_path link_path
```
