This pipeline uses [Independent Components Analysis](https://en.wikipedia.org/wiki/Independent_component_analysis) (ICA) for artifact rejection and source localization. This is implemented in the function `procICAdipfit.m`, which is meant to be called by its wrapper, `procICAdipfit_wrapper.m`. The wrapper contains the many parameters used in the main function.

## Theoretical Background
ICA is a blind source-separation technique that is widely used to decompose distinct neurogenic and artifactual sources of EEG activity (Delorme et al., [2007](http://www.sciencedirect.com/science/article/pii/S1053811906011098), [2012](http://journals.plos.org/plosone/article?id=10.1371/journal.pone.0030135)). Independent components (ICs) have been shown to arise from synchronous activity in distinct cortical patches, despite being blind to electrode locations and source conduction patterns ([Głąbska et al., 2014](http://journals.plos.org/plosone/article?id=10.1371/journal.pone.0105071)). As such, neurogenic EEG IC sources are accurately modeled using one (lateralized) or two (bilateralized) equivalent dipoles. Moreover, compared to non-decomposed data (e.g. scalp projections of ERP components or condition contrasts), equivalent dipole fitting of IC scalp projections results in much lower residual variance (often <10%), suggesting markedly greater accuracy ([Delorme et al., 2012](http://journals.plos.org/plosone/article?id=10.1371/journal.pone.0030135)).
 
For ICA decomposition, the [AMICA](http://sccn.ucsd.edu/~jason/amica_web.html) algorithm is used, which has been shown to result in the greater mutual information reduction and dipolarity than competing algorithms for EEG data ([Palmer et al., 2011](http://sccn.ucsd.edu/~jason/amica_a.pdf)). For source localization, EEGLAB's DIPFIT plugin is used for equivalent dipole fitting of IC scalp projections ([Oostenveld et al., 2011](https://www.cs.tau.ac.il/~nin/Courses/Seminar14a/FieldTrip.pdf))

## Procedure

### Path & Directories
The top of `procICAdipfit_wrapper.m` contains path and directory parameters. The wrapper takes subject # as an input, and assumes that your directory and filename structure is based on subject #. This can be changed in the code.

* Edit the path directory to match the location of your custom path file
* Edit the folders to match your directory structure
    * Input the directory of your PREP file (`procPREP.m` should've made a PREP subdir in the subject dir)
    * Input the directory where the ICA & final datasets will be saved (separate subdirs will be made here)