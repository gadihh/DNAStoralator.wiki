1. [Simulator](https://github.com/NiliStein/DNASimulator/wiki/Modules#simulator)
    1. [Class Variables & Initiation](https://github.com/NiliStein/DNASimulator/wiki/Modules#class-variables--initiation)
    2. [Functions](https://github.com/NiliStein/DNASimulator/wiki/Modules#functions)
        1. [Helpers](https://github.com/NiliStein/DNASimulator/wiki/Modules#helpers)
2. [StrandErrorSimulation](https://github.com/NiliStein/DNASimulator/wiki/Modules#strand_error_sim)
    1. [Class Variables & Initiation](https://github.com/NiliStein/DNASimulator/wiki/Modules#class-variables--initiation-1)
    2. [Functions](https://github.com/NiliStein/DNASimulator/wiki/Modules#functions-1)
        1. [Helpers](https://github.com/NiliStein/DNASimulator/wiki/Modules#helpers-1)
3. [CustomRVContinuous](https://github.com/NiliStein/DNASimulator/wiki/Modules#custom_random_variable)
    1. [Class Variables & Initiation](https://github.com/NiliStein/DNASimulator/wiki/Modules#class-variables--initiation-2)
    2. [Functions](https://github.com/NiliStein/DNASimulator/wiki/Modules#functions-2)
4. [dnaSimulator (app)](https://github.com/NiliStein/DNASimulator/wiki/Modules#app)
    1. [Default Values](https://github.com/NiliStein/DNASimulator/wiki/Modules#default-values)
    2. [Error Simulation](https://github.com/NiliStein/DNASimulator/wiki/Modules#error-simulation) 
5. [SOLQC Integration](https://github.com/NiliStein/DNASimulator/wiki/Modules#solqc-integration)
    1. [About](https://github.com/NiliStein/DNASimulator/wiki/Modules#about)
    2. [Usage](https://github.com/NiliStein/DNASimulator/wiki/Modules#usage)
    3. [Input Files](https://github.com/NiliStein/DNASimulator/wiki/Modules#design-file)
    4. [Output](https://github.com/NiliStein/DNASimulator/wiki/Modules#Output)
    5. [Extra Options](https://github.com/NiliStein/DNASimulator/wiki/Modules#extra-options)
# simulator

```python
class Simulator
```

The class managing the error simulator logics, and holds the attributes needed for error simulation on the strands input file.
It receives its input from the UI and simulates strands duplications according to it.

## Class Variables & Initiation:

```python
def __init__(self, total_error_rates, base_error_rates, input_path, is_stutter_method=False, distribution_info=None, clustering_options=None)
```

***

* `total_error_rates` - Dictionary of the total error rates used in the simulation, as provided in total_error_rates parameter.

Example of a dictionary:
```python
{'d': 0.1, 'i': 0.2, 's': 0.1, 'ld': 0.6}
```
The keys are strings representing **error types**, and the values are their **probabilities**.

**Possible error types for this variable:**
```python
'd'     - deletion (one base)
'ld'    - long deletion (multiple base deletion)
'i'     - insertion
's'     - substitution
```

NOTE: Dictionary can be passed with values as strings, as the constructor can to parse them to floats (using `parse_rates_dictionary(rates_dict)`).

***

* `base_error_rates` - Error rates corresponding to each base, as passed. It's a dictionary of dictionaries for each base.

Example:
```python
{   'A': {'s': 0.1, 'i': 0.2, 'pi': 0.1, 'd': 0.05, 'ld': 0.6},
    'T': {...},
    'C': {...},
    'G': {...}
}
```
The keys are strings representing **bases**, and the values are **error rates dictionaries**.

**Possible keys for this variable:** (Note the UPPERCASE)
```python
'A'
'T'
'C'
'G'
```
**Possible error types for the base error dictionaries:**
```python
'd'     - deletion (one base)
'ld'    - long deletion (multiple base deletion)
'i'     - insertion
's'     - substitution
'pi'     - symbol pre-insertion
```

NOTE: Such dictionary can be passed with rates values as strings, as the constructor can to parse them to floats (using `parse_rates_dictionary(rates_dict)`).

***

* `long_deletion_length_rates` - Based on [SolQC long deletion rates](https://www.biorxiv.org/content/biorxiv/early/2019/11/13/840231/F12.large.jpg?width=800&height=600&carousel=1) (**excluding single base deletion** as it's represented separately in the simulator in the total & base error rates).
It is a dictionary initiated to fixed keys and values (which are approximation of the data shown in SolQC):
```python
{2: 2.8 * (10 ** (-4)),
 3: 7.75 * (10 ** (-5)),
 4: 3.25 * (10 ** (-5)),
 5: 10 ** (-6),
 6: 5.5 * (10 ** (-8))}
```
The keys are **deletion lengths**, and the values are **probabilities**.

***

* `input_path` - Path of input file, as passed. The input file should contain designs separated by newlines, containing only the possible bases in UPPERCASE (A,T,C,G). In the app, the path is provided by the user via the file opening dialog.

**Example of an input file content:**
```
TTGTCACTAGAGGACGCACGCTCTATTTTTATGATCCATTGATGTCCCTGACGCTGCAAAATTTGCAACCAGGCAGTCTTCGCGGTAGGTCC
TGACGCTGCAAAATTTGCAACCAGGCAGTCTTCGCGGTAGGTCATTGATGTCCCTGACGCTGCAAAATTTGCAACCAGGCAGTCTTCGCGGT
AAATTTGCAACCAGAAATTTGCAACCAGAATTCACTAGAGGACGCACGCTCTATTTCAAAATTTGCAACCAGGCAGTCTTCGCGGTAGGTCC
TTGTCACTAGAGGACGCACGCTCTATTTTTATGATCCATTGATGTCCCTGACGCTGCAAAATTTGCAACCAGGCAGTCTTCGCGGTAGGTCC
TTGTCACTAGAGGACGCACGCTCTATTTTTATGATCCATTGATGTCCCTGACGCTGCAAAATTTGCAACCAGGCAGTCTTCGCGGTAGGTCC
```
(Lengths of designs do not matter, but newlines are necessary)

***

* `is_stutter_method` - Boolean, indicates whether the simulator should use stutter method or not. False by default, set to True if stutter method should be used instead of other methods.

Note: Other methods have the same error simulation algorithm but with different rates, therefore no other special statements are needed except the `base_error_rates`. If stutter method is used, `total_error_rates` dictionary is not needed (and if passed, will be ignored). **It is important to pass a base error rates dictionary with 'd','i','s' keys in the sub dictionaries if the stutter method is used!**

Read the Algorithms section for more information about the algorithms used in each method, and the App Overview section for a better understanding of the meaning of these keys and their values.

***

* `distribution_info` - Dictionary containing the information of the desired distribution of the number of copies to generate for each strand. Initiated based on user input:

**Possible dictionary keys and values:**

1. User can supply a dictionary (as explained below) with the the distribution type, function or list of values, minimum and maximum values.
```
'type' : 'continuous' for a random variable, 'vector' for a custom vector of values
'value' : the string of the random variable (IN PYTHON SYNTAX) OR the list of the custom values
'min' : minimum number of copies to generate. required only for type 'continuous'.
'max' : maximum number of copies to generate. required only for type 'continuous'.
```
2. Use default parameter to use default settings (normal distribution with skewness).

**Examples:**

Random variable:
```python
{   'type': 'continuous',
    'value': 'x ** 2',  # Note the python syntax
    'min': 3,
    'max': 100
}
```
Vector: (Read more in the following section)
```python
{   'type': 'vector',
    'value': [1, 10, 5, 9, 6, 200]
}
```
Default: Pass nothing or None.

***

* `random` - Vector of number of copies for each origin strand. **Initiated based on user input in the `distribution_info` variable**:

1. User can supply a vector of integers of the length of the input file (=number of origin strands in input file) which indicates how many copies will be generated for each strand.

**For example:** If the input file has 5 origin strands, the vector can be: `[1, 10, 3, 5, 2]` (the 1st strand in the input will get 1 copy, the 2nd strand in the input will get 10 copies and so on). **If the vector is longer than the actual number of designs**, the redundant values will be ignored. **If it is shorter**, the missing values will be generated randomly between the maximal and minimal values given in the vector.

2. User can supply a random variable. Use default parameter to use default settings (normal distribution with skewness), or pass a string of a continuous variable as required for a custom distribution.

Please refer to the Algorithms section for further explanation.

***

* `min_copies` & `max_copies` - Minimal and maximal number of copies allowed for each strand. Used to generate random numbers of copies for each strand based on the distribution chosen (in case of `'continuous'` distribution `'type'`) between these two values. Please refer to the Algorithms section for more information.


## Functions:

```python
def simulate_errors(self, report_func)
```
Class function. Simulates strands duplication with errors on the strands from the input file. Writes the output into two files:

1. **Clustered** output in **evyat.txt** file in the following format:
```
[original strand][\n]
*****************************[\n]
[copy][\n]
[copy][\n]
...
[copy][\n]
[\n]
[\n]
[original strand][\n]
*****************************[\n]
[copy][\n]
[copy][\n]
...
[copy][\n]
```

2. **Shuffled** output in **errors_shuffled.txt** which contains only the copies, not clustered (without the information on the origins):
```
[copy of some origin][\n]
[copy of some origin][\n]
...
[copy of some origin][\n]
```

This function receives a 'report function' as an argument, which is used to communicate with the GUI in order to provide the user an indication on the processing stage of the errors simulation. Such report function can be found in the app module:
```python
def report_func(self, total_lines, curr_line):
    percent = int(curr_line * 100 // total_lines)
    self.update_progress.emit(percent)
```

***

```python
def pseudo_cluster(start, end, dist)
```
Performs pseudo clustering on a given evyat.txt file. Modifies the file.

This is an example of usage of the clustering option in the app. See the app module section for further information.

**Parameters:**
1. `start` - start index of the cluster's identifier sequence.
2. `end` - end index (not inclusive) of the cluster's identifier sequence.
3. `dist` - maximal edit distance allowed for a sequence to be included in a cluster.

Note: This function generates a temporary file to which it writes the output, deletes the original evyat.txt file and renames the temporary file's name to evyat.txt.


### Helpers:

```python
def mess_output_strands()
```
Messes the output strands using a shuffling program (based on the OS). Creates a temporary file from the evyat.txt to run the shuffle program on it, and creates a new output file errors_shuffled.txt with all output strands shuffled and not clustered.

***

```python
def parse_rate(rate_str) -> float
```
Parses a single string of a numeric value representing a rate. If the parameter is already a float, does nothing (and returns it).

**Parameters:**
`rate_str` - Can be either:

- a number, eg. '0.053' or

- use 10^x exp, eg. '53E-4' (which is equivalent to 0.053 or 53 * 10^(-4))

**Return:** The float value of the given string.

NOTE: If a float is passed as argument, it'll be returned as-is.

***

```python
def parse_rates_dictionary(rates_dict)
```
Parses dictionary's rates to floats if they appear as strings. Handles both "one level" and "two level" dictionaries used in the simulator. **Modifies the passed dictionary!**

**Parameters:**

`rates_dict` - The dictionary to parse.


***

***

# strand_error_sim

```python
class StrandErrorSimulation
```

The class managing the error simulation logics for **a single strand**, and Holds the attributes needed for error simulation on it.
It is used by the [Simulator](https://github.com/NiliStein/DNASimulator/wiki/Modules#simulator) class and receives its arguments from it.

## Class Variables & Initiation:

```python
def __init__(self, total_error_rates, base_error_rates, deletion_length_rates, strand)
```

***

* `total_error_rates` - Dictionary of the total error rates used in the simulation, as provided in error_rates parameter, same as in the [Simulator](https://github.com/NiliStein/DNASimulator/wiki/Modules#simulator) class.

***

* `base_error_rates` - Error rates corresponding to each base, as passed, same as in the [Simulator](https://github.com/NiliStein/DNASimulator/wiki/Modules#simulator) class.

***

* `deletion_length_rates` - As passed, same as in the [Simulator](https://github.com/NiliStein/DNASimulator/wiki/Modules#simulator) class.

***

* `strand` - The strand to simulate the error on, as passed. This is also the final output strand, as it is modified along the error simulation on it.

Example of a strand:
```
TTGTCACTAGAGGACGCACGCTCTATTTTTATGATCCATTGATGTCCCTGACGCTGCAAAATTTGCAACCAGGCAGTCTTCGCGGTAGGTCC
```
(Can be any length)

NOTE: SUPPLY **STRAND ONLY, WITHOUT ANY OTHER CHARACTERS (INCLUDING NEWLINES)!**

***

* `index` - The current index to implement the error on. Initialized to 0.


## Functions:

```python
def simulate_errors_on_strand(self) -> str
```
Class function.
Simulates errors on the given strand and returns the target strand. Use this function for any method EXCEPT stutter.

**Return:** Modified strand (string) after errors simulation.

***

```python
def simulate_stutter_errors_on_strand(self) -> str
```
Class function.
Simulates stutter errors on the given strand and returns the target strand. Use this function for stutter method.

**Return:** Modified strand (string) after stutter errors simulation.


### Helpers:

```python
def simulate_stutter_error_on_base(self)
```
Class function.
Simulates a stutter error on the current base (in the current index), modifies the working strand stored in class.

***

```python
def simulate_error_on_base(self)
```
Class function.
Simulates any error EXCEPT stutter on the current base (in the current index). Modifies the working strand stored in class.

***

```python
def generate_error_type_for_base(self, base) -> str
```
Class function.
Generates an error from the error rates dictionary passed as arguments, and returns the error type generated for the base (string) argument.

**Parameters:**
`base` - The value of the base currently working on: `'A'`, `'T'`, `'C'`, `'G'`.

**Returns:**
* `'d'` - for deletion
* `'ld'` - for long deletion
* `'pi'` - for insertion (base on pre-insertion symbol)
* `'s'` - for substitution

***

```python
def inject_deletion(self, error_type) -> str
```
Class function.
Inject deletion to the given strand, starting from the base in `index` location of the strand. Returns a strand (string) with the injected error.

**Parameters:**
`error_type` - Type of deletion: `'d'` for single base deletion or `'ld'` for long deletion.

**Return:** A strand (string) with the injected deletion.

***

```python
def inject_insertion(self) -> str
```
Inject insertion to the given strand, starting from the base in `index` location of the strand. Returns a strand with the injected error.

**Return:** A strand with the injected insertion.

***

```python
def inject_substitution(self) -> str
```
Inject substitution to the given strand, starting from the base in `index` location of the strand. Returns a strand with the injected error.

**Return:** A strand (string) with the injected substitution.

***

```python
def inject_error(self, error_type: str) -> str
```
Inject the error type to the given strand, starting from the base in `index` location of the strand. Returns a strand with the injected error.

**Parameters:**

`error_type` - Error type to inject ('d', 'ld', 's', 'pi' as documented)

**Return:** A strand (string) with the injected error.

***

***

# custom_random_variable

```python
class CustomRvContinuous(rv_continuous)
```
This class is managing the custom continuous distribution based on probability distribution function string.

## Class Variables & Initiation:

```python
def __init__(self, pdf_str, min_value, max_value)
```
Constructs custom continuous random variable.

**Parameters**:
1. `pdf_str` - Function string with "x" as a function parameter. Can use np for numpy as a part of the expression to evaluate.
2. `min_value` - Lower bound, the lowest possible value of the variable.
3. `max_value` - Upper bound, the highest possible value of the variable.

* `_raw_pdf` - The lambda function evaluated from `pdf_str`.
* `self._integral_value`,`self._integral_error` - Values returned from the calculation of the definite integral of `_raw_pdf` between `min_value` and `max_value`. Calculated by `integrate.quad` from **scipy**.

***

## Functions:

```python
def _cdf(self, x, *args)
```
Overriden function.
An optimized cumulative distribution function, because the generic implementation is very slow.

***

```python
def _pdf(self, x, **kwargs)
```
Overriden function.
Probability distribution function, matching to our use: If value outside the boundaries, pdf must return 0 and otherwise normalizes `raw_pdf` with the integral value.

***

```python
@staticmethod
def multithreaded_rvs(size, pdf_str, min_value, max_value)
```
Multi threaded sampling from a certain probability distribution.

**Parameters:**
1. `size` - Sample size.
2. `pdf_str` - Probability distribution function string.
3. `min_value` - Lower bound.
4. `max_value` - Upper bound.

**Return:** np.ndarray array of size `size` with values sampled based on the probability distribution.

***

```python
@staticmethod
def create_portion_sample_rvs(pdf_str, min_value, max_value, portion_size)
```
Used by the `multithreaded_rvs` funtion: Single job of probability distribution sampling.

Each job should create a separate custom rv class and random state to ensure we don't have any locks that will reduce efficiency.

**Parameters:**
1. `pdf_str` - Probability distribution function string.
2. `min_value` - Lower bound.
3. `max_value` - Upper bound.
4. `portion_size` - Sample size.

**Return:** np.ndarray array of size `portion_size` with values sampled based on the probability distribution.


***

***

# app

```python
class dnaSimulator(QMainWindow, dnaSimulator_ui2.Ui_dnaSimulator)
```
This is the class managing the GUI of the app, and uses the modules above to run its features.

Please refer to pyQT documentation for a better understanding of Qt's API.

Upon initiation, input file path and basic structures of the dictionaries used for the error simulation are initialized:

```python
        self.inputDNAPath = ""
        # self.reconstruction_input_path =

        # initialize general errors
        self.general_errors = {
            'd': '',
            'ld': '',
            'i': '',
            's': ''
        }

        # initialize per-base errors
        self.per_base_errors = {
            'A': {'s': '', 'i': '', 'pi': '', 'd': '', 'ld': ''},
            'C': {'s': '', 'i': '', 'pi': '', 'd': '', 'ld': ''},
            'G': {'s': '', 'i': '', 'pi': '', 'd': 'test', 'ld': ''},
            'T': {'s': '', 'i': '', 'pi': '', 'd': '', 'ld': ''}
        }

        self.dist_info = {
            'type': '',
            'value': '',
            'min': 0,
            'max': 0
        }
```

Then, other attributes used for other features (such as clustering and reconstruction) are initialized as well:
```python
        self.barcode_start = 0
        self.barcode_end = 0
        self.max_clustering_edit_dist = 0

        self.reconstruction_algo = ''
```

And other GUI features are connected to their handlers.

The class also provides a set of class functions allowing the GUI to modify the dictionaries used for the simulation.


## Default Values

The following class functions fill default values of the different available synthesis and sequencing methods that appear in [SolQC](https://www.biorxiv.org/content/10.1101/840231v1.full):
```python
def set_EZ17_values(self)
```
```python
def set_O17_values(self)
```
```python
def set_G15_values(self)
```
```python
def set_Y16_values(self)
```

## Error Simulation

The errors simulation can be run by:
```python
def runErrorSimulator(self)
```
It runs a separate thread of `SimulateErrorsWorker` which creates an instance of the `Simulator` class with the passed arguments and runs it (`run()`):
```python
class SimulateErrorsWorker(QThread):

    def __init__(self, general_errors, per_base_errors, input_dna_path, stutter_chosen, dist_info):
        super(SimulateErrorsWorker, self).__init__()
        self.general_errors = general_errors
        self.per_base_errors = per_base_errors
        self.inputDNAPath = input_dna_path
        self.stutter_chosen = stutter_chosen
        self.dist_info = dist_info

    # See report function explanation in Simulator class
    def report_func(self, total_lines, curr_line):
        percent = int(curr_line * 100 // total_lines)
        self.update_progress.emit(percent)

    def run(self):
        error_sim = Simulator(self.general_errors, self.per_base_errors, self.inputDNAPath
                              , self.stutter_chosen, self.dist_info)
        error_sim.simulate_errors(self.report_func)
```
# SOLQC Integration
## About:
SolQC is a library used to calculate an error score based on a design file and a sequencing file.
* [SOLQC: Synthetic Oligo Library Quality Control tool](https://academic.oup.com/bioinformatics/article/37/5/720/5896982)

## Usage:

![solqc_tab](https://user-images.githubusercontent.com/63462505/182462320-caabeef3-141b-4f59-a29d-e5283f401e11.PNG)


To use the library, a few files are needed:
* design file
* sequnecing file
* configuration file

## Input files:
### design file
A '.csv' file. This file consists of designed DNA that encodes the data. These strands are  synthesized using DNA synthesis.  Each row consists of the barcode (index) and the sequence. 

### Reads file:
A '.text' file. This file contains the absolute (not relative) path to all NGS result file (sequnce files - '.fastq' files).
one path for each file.

### configuration file
A '.json' file. This file includes the configuration settings of the SOLQC library.

Consists of the following fields:

    "prefix" : "ACAACGCTTTCTGTGTCGTG",
    "suffix" : "",
    "length" : 210,
    "barcode_start" : 20,
    "barcode_end" : 32,
    "barcode_tolerance" : 2

* prefix : If supplied will remove all reads not starting with the supplied sequence  
* suffix : If supplied will remove all reads not ending with the supplied sequence  
* length : If supplied and set to a value above 0 will only leave reads with
length - 5 <= len(read) <= length + 5  
* barcode_start : Start position of the barcode  
* barcode_end : End position of the barcode  
* barcode_tolerance: Maximum allowed number of insertion/substitution/deletion errors in the barcode of each reads. Reads with higher number of errors are removed 

## Output
After running, the output is a json file containing the following fields (example):

    "statistics" :  {"substitution" : 0.1, "insertion" : 0.2, "one_base_deletion" : 0.3 , "long_deletion" : 0.4},

    "substitution" : {"a" : 0.5, "c" : 0.6, "g" : 0.7 , "t" : 0.8},

    "insert" : {"a" : 0.9, "c" : 0.5, "g" : 0.5 , "t" : 0.5},

    "pre_insert" :  {"a" : 0.5, "c" : 0.5, "g" : 0.5 , "t" : 0.5},

    "one_base_delete" :  {"a" : 0.5, "c" : 0.5, "g" : 0.5 , "t" : 0.5},

    "long_delete" :  {"a" : 0.5, "c" : 0.5, "g" : 0.5 , "t" : 0.5}

this output can be later used in the error simulator as a custom error profile.

![error sim tab](https://user-images.githubusercontent.com/63462505/182462740-963721e5-3212-4f81-bfd5-308c12bf8ff6.PNG)


## Extra Options

* **Synthesis Technology Name:** for convenience only, will affect the result json file name
* **Synthesis Technology Names:** for convenience only, will affect the result json file name
* **Sample Size:** you can choose to process a smaller percentage of the input sequencing file in order to improve the computation time, this will result in a less accurate error profiling