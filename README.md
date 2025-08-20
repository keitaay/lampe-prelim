# LaTeX Template for BME PhD Written Prelims

This is a LaTeX template for writing the preliminary examination document for the Doctor of Philosophy in Biomedical Engineering at the Ross W. Lampe Jr. Joint Department of Biomedical Engineering at the University of North Carolina at Chapel Hill and North Carolina State University. It's based on the format of applications for the [NIH F31 grant](https://grants.nih.gov/funding/activity-codes/F31.htm).

This template is a modification of the [NIH F31 template](https://www.latextemplates.com/template/nih-grant-proposal) by Velimir "Vel" Gayevskiy, which in turn is derived from templates by Erick Tatro and [Jan Hrabe](https://www.magalien.com/public/nih_grants_in_latex.html). The original template was released under the [Creative Commons BY-NC_SA 3.0 license](https://creativecommons.org/licenses/by-nc-sa/3.0/), which allows for modification and redistribution under the same license, including later versions thereof. In keeping with the spirit of the original license, this repository is released under [version 4.0 of the same license](https://creativecommons.org/licenses/by-nc-sa/4.0/).

## 🛠️ Prerequisites

To use this template, you will need the following software installed on your computer:

- **Anaconda**, the package manager for Python and other languages (the [Miniconda](https://docs.conda.io/en/latest/miniconda.html) variant of Conda is recommended)

- [**Pandoc**](https://pandoc.org/installing.html#conda-forge), a multi-format document converter (can be installed via Conda)

- **TeX Live**, a comprehensive TeX system (can be installed via Conda)

- **Visual Studio Code**, a multi-language, multi-platform code editor that supports LaTeX editing and building.

- **LaTeX Workshop**, a VSCode extension available in [the VSCode Marketplace](https://marketplace.visualstudio.com/items?itemName=James-Yu.latex-workshop) and [OpenVSX](https://open-vsx.org/extension/James-Yu/latex-workshop).


## 🗂️ Folder Structure

The root repository for this template contains the following resources:

- `.vscode/`: Configuration files for Visual Studio Code, which can help you set up a consistent development environment. This includes settings for LaTeX editing and formatting.

- `common/`: Formatting, styles, and other files that are in common across all chapters of the document.

- `frontmatter/`: Files, LaTeX package definitions etc. are included in the front matter of the dissertation. This includes the title page, abstract, acknowledgments, and table of contents.

- `source/`: Parts of the main body of the dissertation. Each part is a separate file that can be included in the main document. This allows you to easily add, move, or delete parts as needed (especially if you're incorporating previously published work that was written using LaTeX).

- `results/`: Results of conversion to other formats, such as HTML or DOCX. Note that, if you used the `build.bash` script to compile the dissertation to a PDF, output artifacts are available in the `logs` subfolder inside this folder.

- `build.bash`: Bash script for quickly building the LaTeX document and generating a PDF.

- `convert.bash`: Bash script for converting the LaTeX document to other formats using Pandoc.

- `main.tex`: The main LaTeX file that includes all the other files and serves as the entry point for compiling the dissertation.

- `environment.yml`: Conda environment file that can help you quickly set up a virtual environment on your local machine. Run `conda env create -f environment.yml` to create the environment, and `conda activate unc-dissertation` to activate it.

- `references.bib`: A BibTeX file that contains all the references used in the dissertation. You can add, remove, or modify entries as needed.


## 🚀 Usage

To use this template, clone the repository and open the primary file, `main.tex`. Edit this file to add your own content, such as your document's title, your name, and paths to different files for each chapter. The template is designed to be modular, so you can easily add or remove chapters as needed.

This template has been tested with `pdflatex`, the same engine used by the online LaTeX-editing service [Overleaf](https://www.overleaf.com/). You can also use other LaTeX engines, such as `xelatex` or `lualatex`, but required edits are at your discretion.

### Set Up a Document

To set up your environment, follow these steps:

1. Install a LaTeX distribution (e.g. [TeX Live](https://www.tug.org/texlive/)) on your computer.

2. Clone this repository to your local machine using `git clone`, or download it as a ZIP file and extract it.

3. Open the folder in your LaTeX editor of choice, or in Visual Studio Code with the LaTeX Workshop extension installed.

### Add New Content

To add new content (such as sections, figures, tables, equations, or appendices), create new `.tex` files in the `source` folder. Then, include them in your main document using the `\input{}` command in `main.tex` or other included files.

For example:

- To add a new section, create a file named `my_section.tex` in the `source` folder and include it in `main.tex` like this:

```latex
\input{source/my_section.tex}
```

- To add a new figure, create a file named `my_figure.tex` in the `source` folder, refer to it using a label like `Figure \ref{fig:example}`, and include it in your document (whether in `main.tex` or in a dependent file) like:

```{latex}
\begin{wrapfigure}{r}{8.5cm} % Example figure with text wrapping
	\includegraphics[width=8.2cm]{Figures/Fig1.jpg}
	\caption{\footnotesize Example wrapped figure. (A) Impressive microscopy image. (B) Impressive data.}
	\label{fig:example}
\end{wrapfigure}
```
- To add a table, follow the same instruction as figures, but use a label like `Table \ref{tab:example}`, and include a table like this:

```{latex}
\begin{wraptable}{r}{6.5cm} % Example table with text wrapping
	\caption{Example Table}
	\begin{center}
		\begin{tabular}{l l r}
			\toprule
			\multicolumn{1}{c}{Column A} & {Column B} & {Column C}\\
			\midrule
			San Diego & 289 & 41\%\\
			Seattle & 262 & 32\%\\
			\hline 
		\end{tabular}\\
		\footnotesize\textsuperscript{a}{All participants clowns.}
	\end{center}
	\label{tab:example}
\end{wraptable}
```

### Generate a PDF of a Document

To generate a PDF of the document, you can use your LaTeX editor's build command. In Visual Studio Code with the LaTeX Workshop extension, you can use the `Build LaTeX project` command (usually bound to `Ctrl+Alt+B` or `Cmd+Alt+B` on macOS).

If you have the document compiler `pdflatex` installed, you can also build the document from the command line by calling the script [`build.bash`](./build.bash) in the root folder of the repository. This script will compile the LaTeX document and generate a PDF file in the `results` folder.

### Convert a Document using Pandoc

To convert the LaTeX document to other formats like HTML or Markdown, you can use the script [`convert.bash`](./convert.bash). This script uses Pandoc to convert the document and will generate the output files in the `results` folder.

## ⚖️ License

This template is released under the [Creative Commons BY-NC-SA 4.0 license](https://creativecommons.org/licenses/by-nc-sa/4.0/). You are free to use, modify, and redistribute this template for non-commercial purposes, as long as you provide appropriate credit and share any derivative works under the same license.
