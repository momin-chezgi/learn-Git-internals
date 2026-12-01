The first video is from Edward Thomson: "[Deep Dive into Git - Edward Thomson](https://www.youtube.com/@NDC)"

![[Pasted image 20261117065612.png]]

One thing is missing: Easy to use!

#### Distributed version control systems:

+ Having a central server is problematic

+ Git represents a directed acyclic graph


+ Git uses SHA1 hash to generate commit's IDs

![[Pasted image 20261117070941.png]]

+ Git snapshots in the every commits
+ Git prevents duplicate saving for the same files

 #### Git Branches are pointers
 + Every branch is represented by a pointer
 + They are stored inside .git/refs/heads
 + HEAD is your current branch
 ### Merges:
 + Git finds the first common ancestors for the two last commits of the merging branches
 + Fast-forward merges
 + Re-base a commit

# My experiences

```
.git/ ------- branches/
		|---- hooks/
		|---- info/
		|---- logs/
		|---- objects/
		----- refs/


```

### Classes:
1. blob
2. tree
3. commit
4. tag : a constant pointer to a tag for versioning, etc.
Example
	git -> a kitchen
	blob -> ingredients
	tree -> recipe 
	commit -> acceptation of the chef to changing the tree

Q: What is a pointer? A typical one or I mean using hash IDs?
Answer: It seems that it is the hash ID







