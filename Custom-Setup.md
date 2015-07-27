Welcome to the sdk wiki!

#Setup

```
gclient config --deps-file tools/deps/dartium.deps/DEPS --name=src/dart https://github.com/algobardo/sdk.git
gclient sync -r custom-tags
./dart/tools/dartium/build.py --mode=Release
```