iterm

```
(issue|fix|fixes|Fix|Fixing|closes|Closes) #([\d]{4,6})
https://github.com/JuliaLang/julia/issues/\2

#([\d]{4,6})
https://github.com/JuliaLang/julia/pull/\1

commit ([\d\w]{40})
https://github.com/JuliaLang/julia/commit/\1

julia commit ([a-z0-9]{10})
https://github.com/JuliaLang/julia/commit/\1

(127\.0\.0\.1:[0-9]{4})
http://\1

(localhost:[0-9]{4})
http://\1

(https?:\/\/(www.)?[a-zA-Z]+(\.[a-zA-Z]+)+(\/(\w|[-_%.#?=&+\\\(\)])+)+)
\1
```