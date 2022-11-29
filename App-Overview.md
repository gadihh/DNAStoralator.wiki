1. [Error Simulator](https://github.com/NiliStein/DNASimulator/wiki/App-Overview#error-simulator)
    1. [Input](https://github.com/NiliStein/DNASimulator/wiki/App-Overview#input)
    2. [Sequencing & Synthesis Technologies](https://github.com/NiliStein/DNASimulator/wiki/App-Overview#sequencing--synthesis-technologies)
    3. [Error Statistics](https://github.com/NiliStein/DNASimulator/wiki/App-Overview#error-statistics)
    4. [Number Of Copies Distribution](https://github.com/NiliStein/DNASimulator/wiki/App-Overview#number-of-copies-distribution)
    5. [Running The Simulator](https://github.com/NiliStein/DNASimulator/wiki/App-Overview#running-the-simulator)
    6. [Output](https://github.com/NiliStein/DNASimulator/wiki/App-Overview#output)
2. [Clustering](https://github.com/NiliStein/DNASimulator/wiki/App-Overview#clustering)
3. [Reconstruction](https://github.com/NiliStein/DNASimulator/wiki/App-Overview#reconstruction)


# Error Simulator

![ErrorSimulatorTab](https://user-images.githubusercontent.com/38611572/108688651-d3469480-7500-11eb-8113-6ac8af416f39.png)


## Input

The simulator will run only when an input file is chosen.

To load a file, click on **Browse** button:

![Browse Button](https://user-images.githubusercontent.com/38611572/108689180-6e3f6e80-7501-11eb-88fe-2c17fc9e8596.png)

And choose your file in the file selection dialog,

or type the file's path in the edit line:

![Input File Path](https://user-images.githubusercontent.com/38611572/108689350-a3e45780-7501-11eb-8e7a-4d4511305726.png)


## Sequencing & Synthesis Technologies

The app provides default values for a few combinations of sequencing and synthesis technologies based on SolQC.

> ![Sequencing & Synthesis](https://user-images.githubusercontent.com/38611572/108691340-10f8ec80-7504-11eb-9e8d-5d52bb4bac6c.png)

To apply the default values, choose first a **Sequencing Technology** (By clicking on the desired technology's radio button). After hitting a button, the available options for it under **Synthesis Technology** will become enabled.

Examples:

> ![MinION Example](https://user-images.githubusercontent.com/38611572/108690290-dc386580-7502-11eb-8b4e-faf0466f6ac7.png)

> ![Illumina NextSeq Example](https://user-images.githubusercontent.com/38611572/108690537-26214b80-7503-11eb-9233-203f28f1381a.png)

> ![Illumina miSeq Example](https://user-images.githubusercontent.com/38611572/108690677-4cdf8200-7503-11eb-95bd-094212d53f08.png)

> ![Stutter Example](https://user-images.githubusercontent.com/38611572/108690813-77313f80-7503-11eb-83a2-c3a9fa127736.png)

Choosing one of the available **Synthesis Technology** options will set the default values in the **Error Statistics** and **Error statistics per base**:

> ![Illumina NextSeq & Twist Example Statistics](https://user-images.githubusercontent.com/38611572/108690946-992ac200-7503-11eb-9c35-378c1ab1cb78.png)


## Error Statistics

It is possible, anytime, to set custom values in the **Error Statistics** and **Error statistics per base**.

To set custom values, simply type the desired values in the corresponding text boxes.

For your convenience, each text box has two arrow buttons which multiply the value set in it by a factor of 10:

> ![Statistics Arrows](https://user-images.githubusercontent.com/38611572/108842917-a8347180-75e2-11eb-8cd0-35f81fcda6b4.png)

Clicking the 🔼 button will multiply the value by 10:

> ![Up Click](https://user-images.githubusercontent.com/38611572/108843095-e6ca2c00-75e2-11eb-873b-dbe5f50730bc.png)

⬇️

> ![Multiplication By 10](https://user-images.githubusercontent.com/38611572/108843275-22fd8c80-75e3-11eb-9c65-14d262423446.png)

Clicking the 🔽 button will divide the value by 10:

> ![Down Click](https://user-images.githubusercontent.com/38611572/108843446-5f30ed00-75e3-11eb-9d68-8dd18c33fd3d.png)

⬇️

> ![Division By 10](https://user-images.githubusercontent.com/38611572/108843545-7ff94280-75e3-11eb-9f96-71209fba63cd.png)


### Error statistics per base

**All methods except the Stutter** use two types of statistics information: Total error rates and error rates by base. (As seen in SolQC)

Error rates by bases are the conditional probabilities of error occurrences of each type for a single base, and therefore the final results of the errors simulation takes them into account as such. (Please refer to the Algorithms section for further explanation)

**In the Stutter method**, however, there is no use of the total errors rate but only the errors per base, and therefore the expected values the results of the error simulation fit the values inserted in the available fields in this method.

Note that in this method, the possible errors are only deletion, stutter and substitution:

> ![Stutter Fields](https://user-images.githubusercontent.com/38611572/108846628-75d94300-75e7-11eb-8043-63a24e804ec8.png)


## Number Of Copies Distribution

By default, designs in the input file will get numbers of copies normally distributed with a certain skewness. (See Modules section for implementation)

It is possible to set custom number of copies for the designs in two ways by checking ☑️ the checkbox:

> ![Custom Distribution Checkbox](https://user-images.githubusercontent.com/38611572/108847177-0f085980-75e8-11eb-9441-bef77d1dd466.png)

When checked, a selection between two types of custom distribution will appear:

> ![Distribution Selection](https://user-images.githubusercontent.com/38611572/108847444-5ee72080-75e8-11eb-98a7-85458b7ae1a5.png)

Selecting one of the options will allow to fill the relevant fields for it, showing a tooltip upon hovering above the **Value** field:

![Tooltip](https://user-images.githubusercontent.com/38611572/108850771-64df0080-75ec-11eb-88ca-d677ccc01d6d.png)

### Continuous

Selecting the **Continuous** type will allow the user to set a custom distribution using a **random variable**:

> ![Continuous Distribution](https://user-images.githubusercontent.com/38611572/108847884-f51b4680-75e8-11eb-956d-ea16253477cb.png)

To use this type of distribution, insert the random variable (We refer to it as "Continuous function" in the tooltip) in **python syntax** ([Check this reference](https://www.w3schools.com/python/python_operators.asp) for example), and set the minimal and maximal amounts of copies for the designs (these are the lower and upper bounds of the distribution).

Please check the Algorithms and Modules sections for a better understanding of this type of distribution.

### Vector

Selecting the **Vector** type will allow the user to set a custom distribution using a **vector of number of copies**:

> ![Vector Distribution](https://user-images.githubusercontent.com/38611572/108850974-9ce64380-75ec-11eb-83e8-9e0864786672.png)

To use this distribution, insert a vector of values in the following format:
```
[x1, x2, ... , xn]
```
While xi is the number of copies for the i'th design in the input file.

Note that the user is responsible for providing a vector in the length as the number of designs in the input file, otherwise:
* If the vector is too long, the redundant values in it will be ignored.
* If the vector is too short, the missing values will be randomly generated between the minimal and the maximal values provided in the vector.

## Running The Simulator

Eventually, when all parameters are set, simply click on the **Run error simulator** button, and wait for it to finish!

![Run Simulator](https://user-images.githubusercontent.com/38611572/108852786-b1c3d680-75ee-11eb-822f-9d9bd8e964d5.png)

For your convenience, a progress bar will appear to indicate the progression of the simulation:

![Progress Bar](https://user-images.githubusercontent.com/38611572/108852546-6c9fa480-75ee-11eb-8a29-fd874bffbf80.png)

## Output

The errors simulator generates two output files:
* evyat.txt
* errors_shuffled.txt

Both files can be found under the `output` directory that's in the package's directory.

**evyat.txt** is the perfectly clustered file of the designs and their copies, in the format:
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

...
```

**errors_shuffled** is a file containing **only the copies**, not clustered, and shuffled (without any order).


# Clustering

![Clustering Tab](https://user-images.githubusercontent.com/38611572/108854208-48dd5e00-75f0-11eb-908c-be94eeb95759.png)

Currently, only a basic pseudo clustering algorithm exists, which filters copies from the evyat.txt file that their barcodes' edit distances are higher than allowed (and leaves the good ones).

To run this clustering, **make sure there is an evyat.txt file in the correct format**, and fill the parameters:
* Barcode Start - the start index of the barcode of the cluster.
* Barcode End - the end index, non inclusive, of the barcode of the cluster.
* Max Edit Distance - the maximal edit distance allowed for a copy to be identified as one that belongs to the cluster.

Finally, Click on **Run Clustering** button.

## Output

The algorithm modifies the evyat.txt file.

# Reconstruction

![Reconstruction Tab](https://user-images.githubusercontent.com/38611572/108855577-d66d7d80-75f1-11eb-82c4-8203c01a028a.png)

Currently, the app provides a few reconstruction algorithms developed in the Technion. All of them read the clustered evyat.txt file.

To run a reconstruction algorithm, choose it from the list of the algorithms on the left under **Pick A Reconstruction Algorithm** and **make sure there is an evyat.txt file in the correct format**:

> ![Choose Reconstruction](https://user-images.githubusercontent.com/38611572/108856090-5bf12d80-75f2-11eb-8fae-0ef2c600641f.png)

Finally, click on **Run Reconstruction** button.

For your convenience, a progress bar will appear.

## Output

The output of the reconstruction will appear on the app's screen, as well as an histogram of the reconstruction errors:

![Reconstruction Output](https://user-images.githubusercontent.com/38611572/108856386-af637b80-75f2-11eb-93fd-7b287a23a073.png)

In addition, the histogram will be saved in two output files:
* histogram.txt - the histogram values.
* histogram.png - The histogram graph.

And the rest of the output will also be saved to files:
* output.txt - The output shown on the upper right of the reconstruction tab.
* output-results-fail.txt - The strands that failed the reconstruction.
* output-results-success.txt - The strands that succeeded the reconstruction. 