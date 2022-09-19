Here are some of the most common MyPy problems we often run into, the examples might avoid a long search on the web:

1. You have defined a function, but the output depends on the input?

```python
def curvature(
    dem: np.ndarray | np.ma.masked_array | RasterType,
    resolution: float | tuple[float, float] | None = None,
    use_richdem: bool = False,
) -> np.ndarray | Raster:
```

You can specify this with `@overloading` directly before the function, as follows:

```python
@overload
def curvature(
    dem: RasterType,
    resolution: float | tuple[float, float] | None,
    use_richdem: bool,
) -> Raster: ...

@overload
def curvature(
    dem: np.ndarray | np.ma.masked_array,
    resolution: float | tuple[float, float] | None,
    use_richdem: bool,
) -> np.ndarray: ...
```
2. Is the above really going to work? Well, actually, no! **Order matters!** Mypy generally considers custom-defined types such as `RasterType` as `Any`. So the first `@overload` can take `Any` as input, which includes anything... iuncluding the NumPy arrays defined in the second `@overload`. In order to work, one always needs to write in last the overload with the broader input type, and the first one with the narrower one!

3. The output depends on the value of a parameter? Consider using `Literal`, for example:

```python
def get_nanarray(self, return_mask: bool = False) -> np.ndarray | tuple[np.ndarray, np.ndarray]:
```

Can be constrained by adding this (Note: for some reason, the default needs to be re-specified in its Literal occurence):
```python
@overload
def get_nanarray(self, return_mask: Literal[False] = False) -> np.ndarray:
    ...

@overload
def get_nanarray(self, return_mask: Literal[True]) -> tuple[np.ndarray, np.ndarray]:
    ...
```

4. When the parameter is located after a default argument, use a `*` to help MyPy look in the right place, and repeat the default function state in one last overload:

```python
@overload
def crop(
    self: RasterType,
    cropGeom: RasterType | Vector | list[float] | tuple[float, ...],
    mode: Literal["match_pixel"] | Literal["match_extent"] = "match_pixel",
    *,
    inplace: Literal[True],
) -> None:
    ...

@overload
def crop(
    self: RasterType,
    cropGeom: RasterType | Vector | list[float] | tuple[float, ...],
    mode: Literal["match_pixel"] | Literal["match_extent"] = "match_pixel",
    *,
    inplace: Literal[False],
) -> RasterType:
    ...

@overload
def crop(
    self: RasterType,
    cropGeom: RasterType | Vector | list[float] | tuple[float, ...],
    mode: Literal["match_pixel"] | Literal["match_extent"] = "match_pixel",
    inplace: bool = True,
) -> RasterType | None:
    ...
```
