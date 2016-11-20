```xml
[gui]
[user]
	name = 
	email =  ##
[core]
	autocrlf = true
	excludesfile = ##
[push]
	default = simple
[gui]
[filter "lfs"]
	clean = git-lfs clean -- %f
	smudge = git-lfs smudge -- %f
	required = true
[pull]
	rebase = true
[rerere]
	enabled = true
[color]
	ui = true
```