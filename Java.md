Use this library with java :

Load an Apng :
```Java
ApngAnimator a =  ApngAnimatorKt.loadApng(imageView, imageUrl);
```

Using kotlin lambda :
```Java
a.onLoaded((animator) -> {
    animator.setOnFrameChangeLister((index) ->
        if (index == 0)
            Log.i(TAG, "Loop");
        }
        return Unit.INSTANCE;
    });
    return Unit.INSTANCE;
});
```