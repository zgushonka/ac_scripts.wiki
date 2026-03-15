Helps you fix situations like this:


![alt](https://github.com/zgushonka/ac_scripts/blob/develop/tools/dummy_scale/Screenshot_2024-06-30_001629.webp?raw=true)

![alt](https://github.com/zgushonka/ac_scripts/blob/develop/tools/dummy_scale/Screenshot_2024-06-30_000906.webp?raw=true)


```
-- Dummy scale
-- zgush v1.3 20240521

selected = selection as array
format "Selected objects count: %\n" selected.count

size = .25
for i = 1 to selected.count do (
	aObject = selected[i]
	if classof aObject == Dummy then (
		aObject.boxsize = [size, size, size]
	) 
)
```