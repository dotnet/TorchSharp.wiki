When you're exploring TorchSharp in a notebook, or debugging in Visual Studio, it's can be very useful to print the contents of tensors using ToString(), just as it is for most data types. ToString() is what the Visual Studio debugger uses by default to show values in the 'locals' or 'autos' windows, too.

However, since tensors can be very large and organized into more than two dimensions, it can be challenging to use the default debugger view to make sense of them, or to fit them in a small area in the UI.

For that reason, and to provide flexibility, we have defined an overload of ToString() that takes additional arguments. It allows you to decide how much information to include, and how to present it.

```C#
public string ToString(TensorStringStyle style,
                       string fltFormat = "g5",
                       int width = 100,
                       CultureInfo? cultureInfo = null,
                       string newLine = "")
```

The most significant of these arguments is the style, which is declared this way:

```C#
public enum TensorStringStyle
{
    Metadata,   // Print only shape, dtype, and device
    Julia,      // Print tensor in the style of Julia
    Numpy,      // Print tensor in the style of NumPy
    Default,    // Pick up the style to use from torch.TensorStringStyle
}
```

The overridden `ToString()` uses the `Metadata` style, which includes the shape, element type, and device of the tensor, but no data.

`Julia` and `Numpy` offer two different styles of organizing the contents of a tensor, either in the style of how the Julia language prints multi-dimensional arrays, or in the style that `numpy` arrays are printed, which is also how PyTorch tensors are printed. We added both styles to TorchShar, since there are plenty of advocates of either style.

Here's a quick look at how the styles differ. First, let's look at a 3x3 matrix filled with the number '1':

```C#
torch.ones(3,3).ToString(TensorStringStyle.Metadata)
[3x3], type = Float32, device = cpu

torch.ones(3,3).ToString(TensorStringStyle.Julia)

[3x3], type = Float32, device = cpu
 1 1 1
 1 1 1
 1 1 1

torch.ones(3,3).ToString(TensorStringStyle.Numpy)

[[1 1 1]
 [1 1 1]
 [1 1 1]]
```

There is not a huge difference between the latter two, by any means. However, the difference is clearer when there are more than two dimensions:


```C#
torch.ones(3,3,3).ToString(TensorStringStyle.Julia)

[3x3x3], type = Float32, device = cpu
[0,..,..] =
 1 1 1
 1 1 1
 1 1 1

[1,..,..] =
 1 1 1
 1 1 1
 1 1 1

[2,..,..] =
 1 1 1
 1 1 1
 1 1 1

torch.ones(3,3,3).ToString(TensorStringStyle.Numpy)

[[[1 1 1]
  [1 1 1]
  [1 1 1]]

 [[1 1 1]
  [1 1 1]
  [1 1 1]]

 [[1 1 1]
  [1 1 1]
  [1 1 1]]]
```

Which one is clearer and easier to read is a matter of individual taste, which is why we included both. For anyone familiar with the Numpy way of representing data, the latter is going to feel familiar.

There's a fourth "style" -- `Default`, which simply picks up the style from a global property, `torch.TensorStringStyle`.

Typing `.ToString(TensorStringStyle.Numpy)` just to get the string representation of a tensor, that is a lot of overhead, especially in an interactive notebook environment. Therefore, we have defined a couple of shortcuts for the common cases -- `str()`, `jlstr()`, and `npstr()`

`jlstr()` takes all the arguments that `ToString()` takes, except for the style -- it is always `Julia`. Likewise, `npstr()` takes all the arguments except the style, which is always `Numpy`. `str()` does take all the arguments, but the style goes last instead of first, so that you don't have to use it if the global default is what you want. `ToString()` couldn't be defined to take a default style argument, since that would not have allowed it to be distinguished from the overridden `ToString()`.

There's also an extension method `print()` which acts a lot like `str()`, but rather than returning a string, it uses `Console.WriteLine()` to output the string representation. This is primarily useful in interactive notebooks, where only the final value of a cell is automatically printed -- if you want more than one tensors printed, you have to use `print()` on all but the last one.

What about the other arguments to `ToString()` and its related functions?

```C#
public string ToString(TensorStringStyle style,
                       string fltFormat = "g5",
                       int width = 100,
                       CultureInfo? cultureInfo = null,
                       string newLine = "")
```

The `fltFormat` is only used when the element type is a floating point or complex type. It defines what formatting to use for each element in the tensor, and is ignored for any other element type. The width is useful for giving the implementation an idea of how wide the area where the string is to be presented is, so that it can choose how to shorten it, if the number of columns is great.

For example, rather than this:

```C#
torch.randn(3,100).jlstr(width:550)

[3x100], type = Float32, device = cpu
 0.39961  0.67923  0.96858  -0.58939  0.30464  -1.4023 0.73922   0.27924  0.15534 -0.17394 -0.75972  -0.4809   0.6488 0.31183   1.4443  0.30188  -1.552  -1.4242  0.95294  -0.79964  -0.19688   0.54915   -1.694 -0.16999  -1.5105   -1.1646  0.26663   0.31835 -0.16399  0.65796  2.3718 -1.4615  -0.21647 -1.8211  -2.2843  0.19584 0.64533   4.0861  -0.3737  0.63961  -1.7271 -0.91983  0.63095 -0.53881 1.1303 0.019958 -0.54106 0.28487  0.46427 -0.87434 -0.46904 -0.98492 0.0066073 -0.77566  -1.3657 -0.69453 0.20453  -0.34611 -0.0044542 -0.58607 -0.41976  0.97061 -1.1706 -2.2289 0.24236 ...
 0.88228 -0.47664 -0.31813   0.60438 -0.05668  -1.1634 -1.9318   -2.3889  0.24335   2.6409  0.07949 -0.43515 -0.60258 0.56644 -0.31572  0.94659 -1.5979   0.3805 -0.48523 -0.042575 -0.077746  -0.61351  -1.2998 0.073437 -0.16761 -0.023346   1.2415 -0.096478  -2.4586 -0.60854 0.53945 0.91313    1.7459 0.51647   1.0187  0.29882 0.83831 -0.74449 -0.76438  0.84669  0.21551  0.97651  0.40308 -0.82097 2.6452   1.6749  0.39924   -1.68 -0.59928 -0.47864  0.62844 -0.91221   -1.5619  -0.1737   2.1091  0.48384 0.31416  -0.68605    -1.0708  0.32494 -0.95945 -0.95971 0.18031 0.55215 0.46873 ...
 -1.1164 -0.52894 -0.20548 -0.016545   0.1275 -0.52425  2.2246 -0.039074 -0.19637  0.54675   1.4729 -0.14612 -0.23858 -1.3437  0.66999 0.085442 0.88969 0.035115  -1.5373   0.91888    1.4123 -0.038741 -0.45409  0.72637 -0.37498  -0.32789 -0.44713   0.91136  -0.8941  0.82456  1.5407 0.38834 -0.041698 0.35848 -0.56781 0.039923 0.35902 -0.10686  0.38838 -0.62046 -0.87547 -0.45941 -0.41666   2.7599 2.1758 -0.18765 0.056884 -1.1636   1.1026  -2.4018 -0.47213   1.1933  -0.99285 -0.23025 -0.28462 -0.80987 -3.3205 -0.089942     1.4988  0.18078  -1.8728  0.16525   1.069  1.5774   1.326 ...
```

you get something like this:

```C#
torch.randn(3,100).jlstr(width:100)

[3x100], type = Float32, device = cpu
    0.38575  0.14682  -1.3343  0.97528  0.16269  0.20911 -1.0213   1.7619  0.42714  -1.2133  1.1741 ...
 -0.0034484   0.8973 -0.24118  0.13032 0.089748  -1.2928 -2.0405  -1.1064 -0.33096 -0.28353 -2.6013 ...
   -0.13793 -0.62087   0.6404 -0.62104  0.73969 -0.58039 0.75774 -0.67249 -0.42547  0.30504 0.32416 ...
```

The culture info argument is what you'd think -- a way to localize how data is presented.

```C#
torch.randn(3,3).str()

[3x3], type = Float32, device = cpu
  0.19155   -1.5751  0.18628
 -0.77029   -2.7259 -0.56538
 -0.27825 -0.095495 -0.51839

torch.randn(3,3).str(cultureInfo: CultureInfo.GetCultureInfoByIetfLanguageTag("sv-se")) // Swedish / Sweden language code

[3x3], type = Float32, device = cpu
  0,92378 −0,29287  −0,4366
 −0,19261 −0,19461  0,18311
   1,5109 −0,73944 −0,36273
```

Finally, the newLine argument control which string to use to represent new lines in the formatting. Since the representation of newLine varies between platforms, ToString() will pick up the platform default, but it may be useful (sometimes) to override and use the newLine of choice:

```C#
torch.randn(3,3).str(newLine: "|\n")

[3x3], type = Float32, device = cpu|
  -1.4442 0.096091   0.32561|
 -0.67556  -1.5253  0.040961|
   2.5447 -0.17895 -0.021136|
```

That particular example makes no sense (to me), but it hopefully demonstrates how the newLine string is used.

Note: if you are using TorchSharp in a notebook, you need to add these lines to the beginning of the notebook, in addition to all the TorchSharp usings:

```C#
using Microsoft.DotNet.Interactive.Formatting;

Formatter.SetPreferredMimeTypesFor(typeof(torch.Tensor), "text/plain");
Formatter.Register<torch.Tensor>((torch.Tensor x) => x.ToString(TorchSharp.TensorStringStyle.Default));
```