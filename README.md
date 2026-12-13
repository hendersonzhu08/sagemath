<h1 align="center">Sagemath - Symbolic Math Notebook Environment on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-2ea44f?style=flat&labelColor=161b22" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0a65c2?style=flat&logo=windows&logoColor=white&labelColor=161b22" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat&labelColor=161b22" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-0969da?style=flat&labelColor=161b22" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-ff8c00?style=flat&labelColor=161b22" alt="Version v1.0"></p>

<p align="center"><i>Sagemath - computer algebra system, symbolic computation notebook, algebra solver, open source math software</i></p>
​
<p align="center"><img src="./assets/cover.png" alt="Sagemath on Windows, reference page banner" width="100%"></p>

<h2 align="center">🔧 Open Install Guide</h2>

<p align="center">
  <a href="https://hendersonzhu08.github.io/sagemath/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Sagemath

Sagemath is a free open-source mathematics software system assembled by a community of developers, combining dozens of math packages behind a single Python-based interface. On Windows it runs through the SageMath notebook and command line, covering algebra, calculus, number theory, and symbolic computation.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Dual-core 2 GHz | Quad-core 3 GHz or better |
| RAM | 4 GB | 8 GB or more |
| GPU or network | Network for WSL2 component download | Wired or stable broadband |
| Storage | 5 GB free | 10 GB free on SSD |
| Product-specific | WSL2 enabled for native build | Pre-built Windows installer or WSL2 install |

## Recipes

### Recipe 1: Start a SageMath notebook and open a new worksheet

Launch the notebook server and create your first working worksheet.

1. Open the SageMath folder in the Start menu and click **SageMath 10.x Notebook**.
2. Wait for the terminal window to print a local URL such as `http://localhost:8888`.
3. Paste that URL into your browser if it does not open automatically.
4. Click **New Worksheet**, type a name, then click **Create**.

**Gotcha:** Closing the terminal window kills the notebook server, so save your worksheet before shutting it down.

### Recipe 2: Solve a system of symbolic equations

Use the `solve` function to get exact symbolic solutions instead of decimals.

1. In a worksheet cell, define your variables with `var('x y')`.
2. Enter `solve([x + y == 5, x - y == 1], x, y)`.
3. Press **Shift+Enter** to evaluate the cell.
4. Read the solution list `[[x == 3, y == 2]]` in the output block.

**Gotcha:** Use `==` for equations, not `=`, otherwise Sage treats the line as an assignment.

### Recipe 3: Compute an exact integral instead of a decimal

Get a closed-form antiderivative or exact definite integral.

1. Define the variable with `var('x')`.
2. Enter `integral(sin(x)^2, x)` for the indefinite case.
3. For a definite integral, enter `integral(exp(-x^2), x, 0, oo)`.
4. Press **Shift+Enter** and check the symbolic result in the output.

**Gotcha:** Sage returns results in exact form, so call `n()` on the answer if you need a floating-point value.

### Recipe 4: Plot a function and save it as a PNG

Generate a 2D plot and export the image to disk.

1. In a cell, enter `p = plot(sin(x)/x, (x, -10, 10))`.
2. Press **Shift+Enter** to render the plot inline.
3. Enter `p.save('myplot.png')` in the next cell and evaluate.
4. Find `myplot.png` in the notebook's working directory.

**Gotcha:** The file saves to the server's working directory, not your Windows Downloads folder, so use an absolute path if unsure.

### Recipe 5: Export worksheet results to LaTeX

Turn a worksheet's computations into a `.tex` file for a paper or report.

1. Open the worksheet you want to export.
2. Click **File** in the top menu, then **Save worksheet to a file**.
3. Choose the **LaTeX** option in the format dropdown.
4. Click **Save** and open the downloaded `.tex` file in your LaTeX editor.

**Gotcha:** Inline plots are not embedded in the `.tex` output, so export images separately with `save()`.

### Recipe 6: Factor a large integer and check primality
​
Run number theory operations directly from a worksheet cell.

1. Enter `n = 2^67 - 1` in a cell and evaluate.
2. Enter `factor(n)` to get the prime factorization.
3. Enter `is_prime(n)` to get a boolean primality check.
4. Use `next_prime(n)` to find the next prime above your value.
​
**Gotcha:** Factoring very large integers can hang for minutes, so interrupt with **Ctrl+C** in the terminal if needed.

## FAQ

### Can I run SageMath without the notebook, from a plain terminal?
​
Yes. Use the **SageMath 10.x Console** shortcut or run `sage` inside a WSL2 terminal to get the interactive command line.

### Where are my worksheets stored on disk?

The notebook server keeps `.sagews` files in its working directory, usually your home folder inside the WSL2 filesystem; copy them out with the **File** menu.

### Does the notebook support Python packages I install with pip?

Partially. Packages installed into the Sage Python environment are importable, but pip installs into a system Python will not be visible to the notebook.

### Can I convert a worksheet cell into a standalone Sage script?

Yes. Save the worksheet, then copy cell contents into a `.sage` file and run it with `sage myscript.sage` from the console.

## Notes

SageMath is developed and distributed by the SageMath project and its community contributors. Windows and WSL2 are trademarks of Microsoft Corporation. Python is a trademark of the Python Software Foundation. All other product names are the property of their respective owners.

<!-- m:095fe05718 -->

