# PROBABILISTIC DATA SYNTHESIS
Synthesize the Word List and Clause List together and format the data for [Probabilistic Data Analysis](https://github.com/TheJellyDonuts/Scripture-Quotation-Identification/wiki/Probabilistic-Data-Analysis) (`prob_analysis.py`). 
The output, `prob_data_raw.json`, is formatted as follows:
```
[
    line_number,
    {
         verse_1: v1_occurences,
         verse_2: v2_occurences,
         verse_3: v3_occurences,
         ...
    }
], ...
```
The line number correlates to the line number of the given clause. The structure following the line number is a dictionary containing every unique verse that any word in the clause was found in. 
![Data Synthesis Flowchart](https://github.com/TheJellyDonuts/Scripture-Quotation-Identification/blob/main/images/prob_data_synthesis.png)