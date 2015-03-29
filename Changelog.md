# Changelog
## v1.2.0
* Added option to set FloatingActionMenu's icon custom animations using AnimatorSet (see sample for usage)
* Removed required ProGuard rule
* Miscellaneous optimizations

## v1.0.1
* Added option to disable FloatingActionMenu's icon animation
```Java
FloatingActionMenu menu = (FloatingActionMenu) findViewById(R.id.menu);
menu.setIconAnimated(false);
```