# Scripture-Quotation-Identification Wiki!
This project was undertaken for the 2023 [LightSys Code-a-thon](https://www.lightsys.org/?page=Code-a-Thon) by Kobe Couvion, Kai Delsing, Stephen Venable, and Michael White with the help of Alan Bunning at the [CNTR](https://greekcntr.org/home/index.htm).

***

### Project goal:
> ***Given a church father's writings, automate the identification of locations of possible New Testament scripture citations, allusions, or paraphrases.***

### <ins>**Background:**</ins>
Many documents of the writings of early church fathers exist. However, currently, the only method of finding scriptural citations in these documents is with a Greek<sup>[1](#GreekNote)</sup> expert digging through the document line-by-line. This is incredibly time-consuming, which creates the demand for an automated tool to perform this task. 

Theoretically, a brute-force tool could be used to forcibly search through every verse in the New Testament; locating every exact quotation in a given document. However, because there were no standardized translations of the Bible at the time of the writings, and the citations were often performed from memory, many flaws were introduced. Examples include spelling errors, changes in word order, citations of fragments of verses, allusions, and combinations thereof. Therefore, a more granular approach must be taken.

### <ins>**Angle of Attack:**</ins>
The most obvious solution for this problem is a form of neural networks and machine learning, in order to detect matches syntactically and based on context. However, given the timeframe of the project (four work days) and the lack of easily-accessible training data, upon Mr. Bunning's suggestions, a probabilistic analysis path was taken.

### <ins>**Program Components**</ins>
| Component | Description |
| ----------- | ----------- |
| [Preprocessor](https://github.com/TheJellyDonuts/Scripture-Quotation-Identification/wiki/Preprocessor) | PreProc Desc |
| [Source Text Parser](https://github.com/TheJellyDonuts/Scripture-Quotation-Identification/wiki/Source-Text-Parser) | STP Desc |
| [Probabilistic Data Synthesis](https://github.com/TheJellyDonuts/Scripture-Quotation-Identification/wiki/Probabilistic-Data-Analysis) | PDS desc |
| [Probabilistic Data Analysis](https://github.com/TheJellyDonuts/Scripture-Quotation-Identification/wiki/Probabilistic-Data-Synthesis) | PDA desc |


### <ins>**Program Flow**</ins>
![Program Flow Image](https://github.com/TheJellyDonuts/Scripture-Quotation-Identification/blob/main/images/Program_Flow.png)

### <ins>**Stack Flow**</ins>
![Program Flow Image](https://github.com/TheJellyDonuts/Scripture-Quotation-Identification/blob/main/images/stack_flow.png)

<a name="GreekNote">1</a>: *This project was originally designed for Greek documents, but it should be language-agnostic for any Unicode documents if the preprocessor is run with an equivalent New Testament CSV in the correct format.*