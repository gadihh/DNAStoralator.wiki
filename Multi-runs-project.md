# DNASimulator
DNA Simulator for Technion

## The main idea behind the project:
>*  Is to provide the user an interface for management of the datasets as well as to make it possible to compare them. <br>
>This is done by implemnting a set of table views that keep track of all the results of Error Simulator,
>Clustering or Reconstruction algorithms being applied on those datasets. <br>
>*  The table allows the user to create a dataset by running for example ErrorSim, delete it, rename and see results of 
>Clustering/Reconstructionvfor this dataset if the results exist from the previous run of the simulator
>in order to prevent redundancy of work.
>*  Another main idea behind the project was to allow parallel simulations, for this part the logic behind 
>the workers and output namings had to be changed. <br>
>Some tables provide a progress bar that visualize the current tasks being done.<br>
>In addition to the progress bar, the row in a table will hold the parameters
>of the specific run to allow to distinguish between them.<br>
>A stop button that kills the specific task is also provded.<br>

## Input/Output files:
> <b>ErrorSim:</b> <br>
>* <b>input:</b> strands to the Errror Simulator are provided through a Browse button. <br>
>* <b>output:</b> is going to <b>\output\error_sim</b> directory. <br>
> For manually inserting datasets to the simulator's interface that should be treated as being produced from <br>
> the errorsim, they need to be placed in the output folder, and have a name starting with "error_". <br>
>
> <b>Clustering:</b> <br>
>* <b>input:</b> input for Clustering is taken from ErrorSim output directiry <b>\output\error_sim</b>. <br>
>* <b>output:</b> is going to <b>\output\clustering</b> directory. <br>
> Pseudo clustered results go to "\pseudo" subfolder, while index based clustering goes into "\clustered".
> For manually inserting datasets to the simulator's interface that should be treated as being produced from <br>
> the clustering, they need to be placed in the output folder, and have a name starting with "clustered_". <br>
>
> <b>Reconstruction:</b> <br>
>* <b>input:</b> input for Reconstruction is taken from ErrorSim and Clustering output directiries: <br>
> <b>\output\error_sim</b> and <b>\output\clustering</b> <br>
>* <b>output:</b> is going to <b>\output\reconstruction</b> directory. <br>
>
> As noted above, datasets created by Clustering start with 'clustered_' prefix, while those created by <br>
> the Errorsim have 'error_' prefix. The next part of the filename consists of two words that describe the <br>
> technology that was used in the creation process. The last part of the name will be a unique identifier <br>
> that is created as a timestamp. This identifier is what is displayed to the user in the tables. <br>
> A user can rename the identifier by double clicking on the relevant cell in the table. <br>
>
> <b>Here are the key words for technologies and some examples:</b> <br>
> <table> <tr> <td>Twist Bioscience + Ilumina miSeq</td> <td>miseq_twist</td> </tr>
> <tr> <td>CustomArray + Ilumina miSeq</td> <td>miseq_custom</td> </tr>
> <tr> <td>Twist Bioscience + Ilumina NextSeq</td> <td>nextseq_twist</td> </tr>
> <tr> <td>Integrated DNA Technology (IDT) + MinION</td> <td>minion_idt</td> </tr>
> <tr> <td>Stutter</td> <td>stutter_def</td> </tr> </table>
>
> A dataset created by Errorsim using Integrated DNA Technology (IDT) + MinION technology <br>
> will have a name as follows with the last part being a timestamp: <b>error_minion_idt_3482734.txt</b> <br>.
> If user wants to externally insert a file into the simulator that should be treated as being produced by <br>
> a specific technology it should be named according the above convention and placed into a relevant directory. <br>

<br>

## Table functionaluty:
>* <b>Errorsim table:</b> lists all datasets that have been created by the errorsim or manually been inserted to the <br>
> errorsim output path. <br>
> Delete button will delete the datasets as well as all the other information that is related to this file, <br>
> such as clustering dictionaries, result entires in json files. <br>
> Upon user's set up of error parameters and pressing "Run ErrorSim", a row will be appended to the table, <br>
> that represents the newly created dataset. A progress bar indicates errorsimulator's process advancement. <br>
>
>* <b>Clustering table:</b> lists all datasets that have been created by the errorsim or manually been inserted to <br>
> the errorsim output path. <br>
> As in the case of Errorsim table's delete, the action will not only delete the datafile but also all the relevant <br>
> info connected to it.
> Upon selecting a specific index and clustering technology all the datasets that already have a result for chosen <br>
> parameters will have their "Show" buttons enabled. <br>
> Pressing the button will display clustering info in the relevant fields.<br>
> Running Clustering with the chosen parameters will overwrite the existing results if the parameters and <br>
> input datasets match or create a new result. <br>
> A clustering process will be represented as a row in a <b>clustering progress table</b>, which lists <br>
> the clustering runs of the current session. <br>
> "Cancel" button will terminate the current run as well as will delete the relevant to the run files. <br>
>
>* <b>Reconstruction table:</b> lists all datasets that have been created by the errorsim, clustering or manually <br>
> been inserted by the user. Upon selection of a specific reconstruction algorithm, all datasets that already have <br>
> a result will habe their "Show" buttons enabled, pressing the button will create a new window that displays the <br>
> reconstruction results for a chosen dataset and algorithm. <br>
> When Run Reconstruction is pressed, a row representing the run will be appended to the <b>Reconstruction progress table</b> <br>
> as in the Clustering case.
>
> All datasets in tables are grouped according to the technology that created the dataset. A user can insert a custom dataset <br>
> into the relevant directory as explained in the input/output section. If the name of the dataset doesn't specify the technology,<br>
> the dataset will appear in the 'Other' group.

## Filtering:
> It is possible to filter datasets through a filter edit line in Clustering/Reconstruction tabs. <br>
> Filtering can be done on name of the dataset, date or clustering purity: pure, index, pseudo. <br>
> Different queries can be concatenated by '+' for example: 'dataset1_ + pure + 15.05.'
 
## New or changed modules:
>1.  <b>table.py</b> 
>
>This module holds all the classes needed to support the concept of model/view/delegate programming for the tables
>that provide an interface for dataset management and access.<br>
>Model holds different kinds of data, and we may choose what data we want to display and what is for internal management.<br>
>For this task we use <b>roles</b> when setting or accessing data. <br>
>For example the data that we want to display will be always mentioned with role <b>Qt.DisplayRole</b>, <br>
>data for internals like flags for enabling buttons or storing the full path to a dataset are managed with role <b>Qt.UserRole</b>. 
><br>
>The module consists of several types of classes, the most fundamental is the TableModel class which acts as a model that
>stores data in hierarchical order for the TreeView to display it. <br>
><br>
>An important aspect of model/view paradigm is that it separates the responsibility for overall Widget epxerience
>between different classes.<br>
>As it was mentioned before, TableModel holds the data that an only be of string type, while the View is displaying this data.<br>
>In order to allow more flexibility and functionality Delegate classes are used to mimic buttons, progress bars, icons or other widgets.<br>
>Delegate is set upon a specific column of a table, for example, button Delegate class will draw fake buttons for the 
>whole column and everytime mouse hovers upon it an Editor which is a real button will be created to allow user interaction.<br>
><br>
>Another type of classes being used is a ProxyModel class which in this case responsible for filtering. This proxy class is <br>
>logically set between the View and the source Model so that it propagates up data to the View that only fits a condition. <br>

<br>

>2. <b>worker.py</b>
>
>Originally ErrorSim and Clustering workers were defined in the app.py module as separate classes and were not suitable for parallelism.<br>
>Their code was refactored into a separate module and was generalized according to a Qt documentation about threading.<br>
>That is, Worker is a QObject class that creates QThread internally and utilizes moveToThread function afterwards.<br>
>ErrorSim/Clustering workers subclass the Worker and implement their own logic. <br>
As originally, in both cases a simulator object is the one to run the main loop of a worker.<br>
>All workers hold info such as input file they work on and other algorithm related parameters to distinguish them from other workers.<br>

<br>

>3. <b>simulator.py</b> and <b>index_clustering</b>
>
>Both are the simulators used inside worker wrappers, in order to allow their termination, a to_terminate flag
> was added, which is being checked inside the main loop and if it's True, the simulator returns and emits a relevant 
> termination signal that is being processed by the app.<br>


<br>

>4. <b>result.py</b>
>
>This module holds the dictionary classes for serialisation of Clustering/Reconstruction results.<br>
>As well as parsing results functions. 
>The results are being stored/downloaded from json files: <br>
><b>\output\clustering\res\results.json</b> <br>
><b>\output\reconstruction\recon_results.json</b> <br>
>The key to a clustering result entry is an input path file, clustering technology and index.<br>
>The key to a reconstruction result entry is an input file and algorithm. <br>
>Reconstruction result entry will aslo store a path to a png of a histogram for visualization of results. <br>

<br>

>5. <b>filepath.py</b>
>
> This module hosts mainly helper functions for string/path/filename manipulations as well ass deleting, renaming, listing files. <br>

<br>

>6. <b>app.py</b>
>
> Added initialization of tables, filling tables logics. As mentioned before, worker classes were extracted into a separate module. <br>
> Minor changes to the logic of runErrorSim, runClustering, run_reconstruction_algo in order to support the new features of tables. <br>
> Added relevant slots for handling workers signals such as worker_done or terminated. Workers themeslves are being stored in lists
> from which they are removed upon end of work or premature termination by stop buttons. <br>
> Added fields that store header information for tables such as names of columns as well as their indices. <br>

<br>

## Known bugs/problems:
> 1. During index clustering in case an input dataset is not suitable for chosen technology and index, a bug of division by zero will occure. <br>
> 2. The Stolarator's version that we worked on doesn't produce output dataset of index clustering (only statistics are produced). <br>
> When the output will be implemented there will be a need of incorporating this file into the table model. <br>
> 3. Iterative.exe yields "Failed opening input file!" error message. <br>
> 4. No functioning CPL executable supplied.
