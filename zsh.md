.zshrc
```
precmd() {
  echo -e "\033]6;1;bg;blue;brightness;255\a"
}

DISABLE_AUTO_TITLE="true"
```

.julia/config/startup.jl
```
print("\033]0;Julia $VERSION\007")
```