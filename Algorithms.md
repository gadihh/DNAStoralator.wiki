1. [Error Simulation](https://github.com/NiliStein/DNASimulator/wiki/Algorithms#error-simulation)
    1. [General Methods](https://github.com/NiliStein/DNASimulator/wiki/Algorithms#general-methods)
    2. [Stutter](https://github.com/NiliStein/DNASimulator/wiki/Algorithms#stutter)
2. [Number of Copies Distribution](https://github.com/NiliStein/DNASimulator/wiki/Algorithms#number-of-copies-distribution)
   1. [Normal Skewed Distribution (default)](https://github.com/NiliStein/DNASimulator/wiki/Algorithms#normal-skewed-distribution-default)
   2. [Custom Random Variable](https://github.com/NiliStein/DNASimulator/wiki/Algorithms#custom-random-variable)
   3. [User Defined Vector](https://github.com/NiliStein/DNASimulator/wiki/Algorithms#user-defined-vector)
3. [Pseudo Clustering](https://github.com/NiliStein/DNASimulator/wiki/Algorithms#pseudo-clustering)


# Error Simulation

0. Count the number of the designs in the input file and store it in `num_values` variable.
1. Check the distribution type (`distribution_info`) and generate a vector of number of copies according to it, and store it in `random` variable: (See Number of Copies Distribution for further explanation) 
    1. If it's the default (`None`): Use default distribution - skewed normal distribution.
    2. If it's a custom continuous (`distribution_info['type'] == 'continuous'`): Use `CustomRvContinuous` as explained in the class documentation.
    3. If it's a vector (`distribution_info['type'] == 'vector'`): Use the vector passed in `distribution_info['value']`.
2. For each design, copy it the corresponding generated number of times in `random` vector and simulate error on each copy:
    1. Write the design and a separator line to evyat.txt
    2. Get the number of copies for the current strand: Let `i` be the i'th strand in the input file. Therefore:
        1. If `i < length(random)`: There is a valid value in `random[i]` representing the number of copies for this strand, so use it: `num_copies <- random[i]`. Precisely, there always will be a valid value in the default and continuous settings. The only case in which it can be missing is the custom user defined vector. In this case, we use all the valid values available from the user defined vector and once we reach its end we do as following.
        2. Otherwise: Generate a random number between the minimal and maximal values that appear in the vector: `num_copies <- random(min_copies, max_copies)`
    3. Do the simulation on a copy of the design `num_copies` (the generated number of copies) times:
        1. Create a copy of the design.
        2. Run the strand error simulation according to the method (General or Stutter). (See explanation below)
        3. Write the output to evyat.txt.
    4. Write two newlines when all copies of a design are simulated.
3. Create a new output file errors_shuffled.txt with the copies only, shuffled, using a shuffling program.

## General Methods

1. Error raffle
2. Error injection

Let `index` be the current base's index in the strand. (starting from 0)

### 1. Error Raffle

Each strand has a chance of multiple error occurrences, independent of previous happenings and not affecting the following.

The error is drawn as below.

Let:

* **d** - be the probability of **single deletion** error occurrence. (0<d<1)
* **ld** - be the probability of **long deletion** error occurrence. (0<ld<1)
* **pi** - be the probability of **insertion** error occurrence based on the pre-insertion symbol. (0<pi<1)
* **s** - be the probability of **substitution** error occurrence. (0<s<1)

(All according to the selected method)

And let **n** be the complementary probability to error occurrence (of all types), that is the probability to receive a strand with no errors. (0<n<1)

That implies for the beginning that `d + ld + pi + s + n = 1`.

1. Let `error_sum <- d + ld + pi + s`
2. `n <- 1 - error_sum`
3. Draw an option `draw` between `n` and `error_sum` based on their weights. Let's notate them as 'n' (= no error) and 'y' (= yes, simulate error)
4.
    1. If `draw == 'n' `: Do nothing
    2. If `draw == 'y' `:
        1. Draw an error type based on the probabilities of the current base.
        2. Inject the error of the chosen type.

### 2. Error Injection

* For deletion:
    1. Go to `index` base of the duplicated strand.
        1. For single base deletion: delete the base.
        2. For multiple base deletions: draw a deletion length between 2,...,6 with the corresponding weights for each case.
    2. Delete the base(s) in `index` (and to the right) and shift left the content to the right. Remain on the same index. (The next base to simulate is in the same place after deletion)
* For insertion:
    1. Go to `index` base of the duplicated strand, and draw a base for insertion according to the probabilities of symbol insertion for the current base (`i` key in the `base_error_rates[base]` dictionary).
    2. Shift right one base from that index and fill the gap with the inserted base.
* For substitution:
    1. Go to `index` character of the duplicated strand.
    2. Draw a random substituting base out of the different bases from the current.
    3. Replace the base in `index` with the new base.


## Stutter

Iterate over all bases, and for each base:

1. Deletion draw
2. Stutter
3. Substitution

After the new strand was generated, iterate over all bases again, and for each base inject substitution in the given rate.

### 1. Deletion draw

let:
* **d** - be the probability of **single deletion** error occurrence. (0<d<1)

Note: There are no long deletions in this method.

1. Draw an option `draw` between `y` (=yes) and `n` (=no), with the weights of d and 1-d correspondingly.
2.
    1. If `draw == 'n' `: Continue to Stutter.
    2. If `draw == 'y' `: Inject deletion of the base, and move to the next base.

### 2. Stutter

let:
* **i** - be the probability of **stutter** insertion error occurrence. (0<i<1)

1. Draw an option `draw` between `y` (=yes) and `n` (=no), with the weights of i and 1-i correspondingly.
2.
    1. If `draw == 'n' `: Continue to next base.
    2. If `draw == 'y' `: Inject stutter insertion error to the base, and repeat stutter error draw.

### 3. Substitution

let:
* **s** - be the probability of **substitution** error occurrence. (0<s<1)

For each base in the stutter-error-injected strand:

1. Draw an option `draw` between `y` (=yes) and `n` (=no), with the weights of s and 1-s correspondingly.
2.
    1. If `draw == 'n' `: Continue to next base.
    2. If `draw == 'y' `: Inject substitution error to the base while the substituting base is chosen randomly, and continue to the next base.


***




# Number of Copies Distribution

To simulate a real-life sequencing & synthesis, the app provides several methods to generate random values of number of copies for each design.

By default, the simulator generates values based on normal skewed distribution with fixed values, but this setting can be changed, as explained in the App Overview section.

## Normal Skewed Distribution (default)

Implementation is based on [this Stackoverflow post](https://stackoverflow.com/questions/24854965/create-random-numbers-with-left-skewed-probability-distribution).

We use **scipy**'s `skewnorm.rvs(...)` function. Please refer to its documentation for further information.

We define:
```python
max_copies = 499
skewness = 10  # Negative values are left skewed, positive values are right skewed.
```
As the default values for the skewed normal distribution sampling, while the size of the sample is `num_values` from the errors simulation algorithm.

The result is saved to the `random` class variable:
```python
self.random = skewnorm.rvs(a=skewness, loc=self.max_copies, size=num_values)  # Skewnorm function
```

To make sure `random` vector generated is between `min_copies` and `max_copies`, we perform shifting and standardizing operations on it, and eventually round the values to get integers.
```python
self.random = skewnorm.rvs(a=skewness, loc=self.max_copies, size=num_values)  # Skewnorm function
self.random = self.random - min(self.random)  # Shift the set so the minimum value is equal to zero.
self.random = self.random / max(self.random)  # Standardize all the values between 0 and 1.
self.random = self.random * self.max_copies  # Multiply the standardized values by the maximum value.
self.random = self.random + self.min_copies  # avoid below minimum
self.random = [round(x) for x in self.random]  # convert to integers
```


## Custom Random Variable

In case of a custom random variable, we use `multithreaded_rvs` function of the `CustomRvContinuous` class:
```python
raw_samples = CustomRvContinuous.multithreaded_rvs(size=num_values,
                                                   pdf_str=self.distribution_info['value'],
                                                   min_value=self.distribution_info['min'],
                                                   max_value=self.distribution_info['max'])
            
```
That is, we use the same `num_values` from the errors simulation as the sample size, the `'value'` key in `distribution_info` holds the probability function to evaluate, and `'min'` & `'max'` values are the boundaries. (As explained in the Modules section)

Generally, the `raw_samples` vector is generated in the following way:
1. Evaluate the function string to a lambda function.
2. Calculate the definite integral of the evaluated lambda function from `min` to `max`.
3. Normalize the lambda function (so the definite integral will be equal to 1): Divide it by the value from the previous step.
4. Use `rvs(...)` function of `rv_continuous` class to generate the vector.

Example of steps 2 & 3 for the string `x**2`, `min = 10`, `max = 200`:

![Integration of x^2](https://user-images.githubusercontent.com/38611572/108875443-decfb380-7605-11eb-989b-1ebcb986ecc8.png)

Which results in a normalized function in step 3...

![Normalized](https://user-images.githubusercontent.com/38611572/108875924-5a316500-7606-11eb-8d38-312192d44723.png)


Once the `raw_samples` vector is ready, its values are rounded to integers.


## User Defined Vector

In this case, the user is responsible for supplying an intact vector of values, in which the i'th value will represent the number of copies that the i'th design will get.

If the user provides a vector that is too long - the last redundant values will be ignored.

If the user provides a vector that is too short - the missing values will be randomly generated between the minimal value and the maximal value in the vector:
```python
self.random = self.distribution_info['value']  # The vector provided by user is saved in the random variable if the Simulator class
self.min_copies = min(self.random)
self.max_copies = max(self.random)

...

num_copies = random.randint(self.min_copies, self.max_copies + 1)
```


***

# Pseudo Clustering

The app provides a clustering tool for example, which performs a lossy pseudo clustering based on the edit distance of the copies from the designs as follows: It reads the evyat.txt file (which is the perfectly clustered output from the errors simulation), and for each design it writes to a temporary file the design (+ separator line) and its copies that the edit distance of their desired barcodes is smaller than the maximal allowed (and emits the others).

This is done with the `pseudo_cluster(start, end, dist)` function (See Modules sections for more information), where the `start` and `end` arguments represent the start index and end index (not inclusive) of the barcode, and `dist` is the maximal edit distance allowed.

To calculate the edit distance, we save both the design barcode and the copy strand barcode (`design_barcode`, `copy_strand_barcode`), both read from the evyat.txt file, and use **edlib** module to calculate the edit distance:

```python
import edlib
...
edit_distance = edlib.align(design_barcode, copy_strand_barcode)['editDistance']
```
We use default mode for edit distance calculation (See edlib.align documentation) which is 'NW', global alignment method. This is the standard Levenshtein distance.

Once all designs and copies are checked, the original evyat.txt is deleted, replaced by the temporary file as it is renamed to evyat.txt.