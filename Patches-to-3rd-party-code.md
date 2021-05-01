There are some instances in which third-party code had to be modified (for instance when errors have been found which haven't been dealt with by the maintainers). This has the problem that if the third-party code gets updated the local changes are lost.

After each update, we need to check if they were overwritten to reapply them.

~~Strikethroughed~~ changes are no longer necessary.

## Modules 

### draggableviews

* [Remove Notice](https://github.com/IMAGINARY/imaginary-web/commit/c4383187ea6044a28b1edb99d583b7f68afbb502)

### pubdlcnt

* [Community patch re:preg_replace](https://github.com/IMAGINARY/imaginary-web/commit/9d719147da61e0f00ea1563b0a352f1975e1d20f)

### smart_trim

* [Enable translation of "Read more" in teasers](https://github.com/IMAGINARY/imaginary-web/commit/9190fb640d818fd46d2043d4ecdae2e3bb7c13f5)

### typogriphy

* [revert window control regexp](https://github.com/IMAGINARY/imaginary-web/commit/f97538a67f26b4f913ffedd3f5daa048e31e019c) ([issue reported](https://www.drupal.org/node/2618056))

### views_timelinejs

* ~~[Fix rendering images when none are loaded](https://github.com/IMAGINARY/imaginary-web/commit/a88fb0bce9e5fe3232b4bcef1fe50aa5d7da0348) (official patch from the dev branch)~~
* ~~[Fix default font setting](https://github.com/IMAGINARY/imaginary-web/commit/80860c7fd2185180d5ad91b4c13dcacb36318557) ([submitted to maintainer](https://www.drupal.org/node/2531566))~~
* ~~[Extra fix requested by maintainer](https://github.com/IMAGINARY/imaginary-web/commit/19c0538d1f4c5bdde876f1d68cff9f69a1cebfcb) ([submitted to maintainer](https://www.drupal.org/node/2531566))~~

## Themes

### sasson 

Changes to phamlp:

* [Non static methods called as static](https://github.com/IMAGINARY/imaginary-web/commit/be38712ab19bea63ab484bd28b0aaf059a611881)
* [Fix built-in SASS compiler](https://github.com/IMAGINARY/imaginary-web/commit/82b530cc348ed56850971b89228d83941aa7aaaf)

