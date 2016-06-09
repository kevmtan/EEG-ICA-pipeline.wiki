Kevin Tan's EEGLAB pipeline performs ICA-based preprocessing and source-localization. The pipeline is designed for ERP analyses, but can be modified for any epoch-based analysis. Preprocessing is fully-automated, while source localization can be fully- or semi-automated.

The pipeline contains three stages: 1) PREP for early-stage preprocessing 2) ICA decomposition and source-localization 3) late-stage preprocessing that readies data for further analyses (e.g. EEGLAB's [http://sccn.ucsd.edu/wiki/Chapter_02:_STUDY_Creation study structure]). The 2nd and 3rd stages are run separately so that data processing can be optimized for each purpose. 

This pipeline is very computationally intensive, and requires the use of an HPC cluster. Using 36 threads, a 1hr EEG recording (136ch @ 512Hz) takes 12hr+ to complete. For faster preprocessing, there are [http://erpinfo.org/erplab/erplab-documentation less intensive pipelines] available.

Code can be '''[https://github.com/kevmtan/EEGpipeline downloaded here]''' for illustrative purposes only – code is not actively maintained</u>!

<blockquote>[https://raw.githubusercontent.com/kevmtan/EEGpipeline/master/Pics/beforeAfter_1.png [[https://github.com/kevmtan/EEGpipeline/blob/master/Pics/beforeAfter_1.png]]]
Channel-space EEG epochs before (left) and after (right) artifactual IC removal in stage 3 of the pipeline</blockquote>
== Setup ==
This guide and its code are tailored for .bdf recordings from CMU Psych's BioSemi. It has been tested on CNBC's [http://twiki.cnbc.cmu.edu/bin/view/CnbcUsers/WebHome Psych-O] cluster, using Matlab 2013a (should work up to Matlab 2014a). To use 2013a on Psych-O, enter <code>mode load matlab-8.1</code> each time you open a session.

=== Installation instructions ===
* Install latest EEGLAB in your user MATLAB directory
* Run EEGLAB and install the required plugins (GUI method highly recommended)
** Click <code>File > Manage EEGLAB extensions > Data import extensions</code> then install: 
*** Biosig toolbox
** Click <code>File > Manage EEGLAB extensions > Data processing extensions</code> then install:
*** Fieldtrip-lite ([https://www.cs.tau.ac.il/~nin/Courses/Seminar14a/FieldTrip.pdf Oostenveld et al., 2011])
*** MARA (Multiple Artifact Rejection Algorithm; [http://behavioralandbrainfunctions.biomedcentral.com/articles/10.1186/1744-9081-7-30 Winkler et al., 2011])
*** PrepPipeline ([http://journal.frontiersin.org/article/10.3389/fninf.2015.00016/full Bigdely-Shamlo et al., 2015])
*** firfilt (Finite Impulse Response Filter; [http://home.uni-leipzig.de/~biocog/eprints/widmann_a2015jneuroscimeth250_34.pdf Widmann et al., 2015])
*** AMICA* (Adaptive Mixture ICA; [http://sccn.ucsd.edu/~jason/amica_a.pdf Palmer et al., 2011])
*** FASTER* ([http://www.sciencedirect.com/science/article/pii/S0165027010003894 Nolan et al., 2011])
*** * If they do not appear in the GUI, manually install [http://sccn.ucsd.edu/~jason/amica_web.html AMICA] & [https://sourceforge.net/projects/faster/ FASTER] to your EEGLAB plugin directory
* Add the EEG base directory and PrepPipeline base+subdirectories to your Matlab path. Save this path to your home MATLAB folder, you'll have to manually load it each time you start Matlab

'''NOTE:''' The supplied code will need editing to match your directory structure, filenames, and preferred parameters. Newer versions of the above may also require changes in the code. For example, AMICA functions change names for each version, so that would need to be updated.

=== EEGLAB settings === 
The image to the left shows the settings that should be used for preprocessing and single-subject analysis. However, the functions in the supplied code will apply custom EEGLAB settings. It's best to check your settings each time you start EEGLAB: <code> File > Memory and other options</code>
* DISABLE "use single precision", as double precision computation is essential because round off in single precision quickly destroys any natural commutativity of the linear operations ([http://journal.frontiersin.org/article/10.3389/fninf.2015.00016/full Bigdely-Shamlo et al., 2015]). 
* ENABLE "scale ICA activity by root mean square (RMS)." This takes the RMS of each channel's contribution to an IC. Effectivity, this shows an IC's activation as its relative contribution to the total EEG data, making ICs comparable to each other ([https://books.google.com/books?id=yaBiwMMLpE8C&lpg=PA675&ots=QkQgQkY_qy&dq=ica%20root%20mean%20square%20eeg&pg=PA675#v=onepage&q=ica%20root%20mean%20square%20eeg&f=false Zavala-Fernandez et al., 2007])
* DISABLE "keep at most one dataset in memory" for pre-processing and single-subject analysis. ENABLE this setting for multi-subject analysis via EEGLAB's [http://sccn.ucsd.edu/wiki/Chapter_02:_STUDY_Creation study structure].

== Stage 1 – PREP pipeline ==
PREP is an early-stage preprocessing scheme that 1) removes line (electrical) noise 2) identifies and interpolates bad channels 3) performs "robust referencing" of EEG data to the cleaned scalp channel average ([http://journal.frontiersin.org/article/10.3389/fninf.2015.00016/full Bigdely-Shamlo et al., 2015]). PREP'd EEG data will act as the "base dataset" in this pipeline, and will be independently processed twice.

=== Running PREP on raw Biosemi data ===

The supplied code includes <code>procPREP.m</code>, a function that imports .bdf files into EEGLAB then runs it through PREP.

This function takes subject # as its input argument. It assumes that your directory structure and filenames are based on subject numbers – if not, this can be easily changed in the code. This function creates a /PREP folder, where it saves the PREP'd .bdf data as <code>*_PREP.set</code>. 

'''PREP Parameters''' 

Near the top of <code>procPREP.m</code> are parameters to be used in PREP. These parameters are explained in a file in the PREP plugin folder: [https://github.com/VisLab/EEG-Clean-Tools/blob/master/PrepPipeline/utilities/getPipelineDefaults.m PrepPipeline/utilities/getPipelineDefaults.m] 

The parameter values written in the function are what I prefer for our BioSemi:
* The channel parameter values are optimized for our BioSemi; I don't recommend altering.
* The bad channel parameters values are more flexible, and can be changed for your needs
** I found PREP's default bad channel detection parameters to be too aggressive for our BioSemi, as they often resulted in 20–30 "bad channels"/recording
** Many of the artifacts that appear to cause bad channel detection can actually be easily removed via ICA (e.g. eye blinks, muscle noise). 
** Thus, I disabled RANSAC, and made the other bad channel detection parameters more liberal, resulting in a more reasonable 0-10 bad channels/recording
