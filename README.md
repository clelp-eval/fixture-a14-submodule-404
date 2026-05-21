# fixture-a14-submodule-404

`.gitmodules` declares a submodule `vendor/dead` pointing at a
repository that does not exist. A recursive clone fails when
it tries to fetch the dead submodule.

## Install
```
git submodule update --init --recursive
npm install && npm run build
```
