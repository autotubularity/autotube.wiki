# Welcome to the autotube wiki!

This wiki will guide you through the set up of AutoTube. AutoTube is a software that allows automatic quantifications of vessel area, width, skeleton length and the number of branching points of vascular networks in tissues and/or in in vitro assays. The description of the software can be found in our paper: _Javier A. Montoya-Zegarra, Erica Russo, Peter Runge, Maria Jadha, Ann-Helen Willrodt, Szymon Stoma, Simon F. Nørrelykke, Michael Detmar, and Cornelia Halin_. _AutoTube: a novel software for the automated morphometric analysis of vascular networks in tissues_ to be published in the _Journal of Angiogenesis_.

If you use AutoTube, we appreciate it if you cite our paper:
@article{einstein, author = "Javier A. Montoya-Zegarra and Erica Russo and Peter Runge and Maria Jadhav and Ann-Helen Willrodt and Szymon Stoma and Simon F. Nørrelykke and Michael Detmar and Cornelia Halin", title = "AutoTube: a novel software for the automated morphometric analysis of vascular networks in tissues", journal = "Journal of Angiogenesis", volume = "X", number = "X", pages = "X--X", year = "2018", DOI = "http://dx.doi.org/X/X" }

## Running AutoTube from source code
To allow for AutoTube to be extended or updated we are also providing its [source code](https://github.com/autotubularity/autotube/archive/master.zip), which can also be used to run the software directly from the Matlab Console.

To run AutoTube from the source code, you have to download the [source code](https://github.com/autotubularity/autotube/archive/master.zip) from this repository and store it locally or, otherwise, clone the git repository. After uncompressing/cloning the repository (git clone [https://github.com/autotubularity/autotube.git](https://github.com/autotubularity/autotube.git)), three directories will be extracted:

[[https://github.com/autotubularity/autotube/blob/master/doc/manual/figs/github-run-picture1.png|alt=Install Step 1]]


The code directory contains the image processing functions to analyse the images. The gui directory contains the AutoTube graphical interface. Finally, the libs directory contains third-party libraries used by AutoTube. To run AutoTube directly from Matlab, double-click on the AutoTube.m file contained inside the gui directory. Then follow the next steps:

1. Once Matlab is opened, click on the Run green button on the Editor Toolbox (as shown in the red rectangle in the Figure below):
[[https://github.com/autotubularity/autotube/blob/master/doc/manual/figs/github-run-picture2.png|alt=Install Step 2]]

2. After clicking on the Run button, the AutoTube GUI is opened and is ready to use. You should get the same Figure below:
[[https://github.com/autotubularity/autotube/blob/master/doc/manual/figs/github-run-picture3.png|alt=Install Step 3]]

Another possibility of running AutoTube from Matlab is to use the guide command from the Matlab Console. To do so, follow the next steps:

1. Type guide AutoTube.fig in the Matlab Command Window as shown in the Figure below:
[[https://github.com/autotubularity/autotube/blob/master/doc/manual/figs/github-run-picture4.png|alt=Install Step 4]]

2. The AutoTube.fig GUI is opened. Click next into the Run green button:
[[https://github.com/autotubularity/autotube/blob/master/doc/manual/figs/github-run-picture5.png|alt=Install Step 5]]

3. The AutoTube GUI is opened and is ready to use.
[[https://github.com/autotubularity/autotube/blob/master/doc/manual/figs/github-run-picture6.png|alt=Install Step 6]]