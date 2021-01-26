## Introduction
The modules available in DS4SE for computing metrics from source code written in java and python leverage on third party libraries. Specifically, [radon tool](https://radon.readthedocs.io/en/latest/) for python and [CK package](https://github.com/mauricioaniche/ck) for java. The following ...
describes the metrics available with each one of these external packages.


## Python

Further information can be found at the [documentation page](https://radon.readthedocs.io/en/latest/)

Radon package groups the provided metrics into the following categories:

* Raw metrics
* Cyclomatic Complexity (i.e. McCabe’s Complexity)
* Halstead metrics
* Maintainability Index


#### Raw metrics

* loc: Total number of lines of code    
* lloc: The number of logical lines of code. (Each logical line contains exactly one statement)
* sloc: Number of source lines of code. ()
* comments: Number of comment lines. (Single comment lines #, multi-line strings are not counted as comments but as strings)
* multi: Number of lines corresponding to multi-line strings
* blank: Number of blank lines

#### Cyclomatic complexity
* complexity: number of decisions a block of code contains plus 1


#### Halstead metrics
* η<sub>1</sub>: Number of distinct operators
* η<sub>2</sub>: Number of distintct operands
* _N<sub>1</sub>_: Total number of operators
* _N<sub>2</sub>_: Total number of operands

Other metrics can be calculated with respect to the later ones

* vocabulary: η=η1+η2
* length: N=N1+N2
* calculated_length: N^ =η1log2η1 + η2log2η2
* volume: V = N log<sub>2</sub>η
* difficulty: D = η1/2 + N2/2
* effort: E = D*V
* time: T = E / 18  seconds
* bugs: B = V / 3000

#### Maintainability index
This  metric which measures how maintainable (easy to support and change) the source code is. It is used in several automated software metric tools, including the Microsoft Visual Studio development environment, which uses a shifted scale (0 to 100) derivative

* Score (0-100): ![Formula](https://drive.google.com/file/d/1SoW__XLnwUjGeAnXFMGwyhXYe_LR6T6R/view?usp=sharing)
* Rank: 
   - A if score>19;
   - B if 9<score≤19;
   - C if score≤9.

Radon documentation mentions: _Maintainability Index is still a very experimental metric, and should not be taken into account as seriously as the other metrics._



## Java

Further information can be found at [Github repo](https://github.com/mauricioaniche/ck).

It is important to remark that there are some available metrics through CK package for different granularity (class level). However, the metrics used so far, are focused on method level, and could be extended.

* wmc: Weight Method Class or McCabe's complexity
* total Methods Quantity: 
* staticMethodsQuantity 
* publicMethodsQuantity 
* privateMethodsQuantity 
* protectedMethodsQuantity 
* defaultMethodsQuantity 
* abstractMethodsQuantity 
* finalMethodsQuantity 
* synchronizedMethodsQuantity 
* totalFieldsQuantity 
* staticFieldsQuantity 
* publicFieldsQuantity 
* privateFieldsQuantity 
* protectedFieldsQuantity
* defaultFieldsQuantity 
* visibleFieldsQuantity 
* finalFieldsQuantity 
* synchronizedFieldsQuantity 
* nosi: Number of static invocations invocations to static methods 
* loc: Lines of code
* returnQuantity: number of return
* loopQuantity: The number of loops (i.e. for, while).
* comparisonsQuantity (i.e., == and !=).
* tryCatchQuantity: number of try-catch blocks.
* parenthesizedExpsQuantity: number of expressions inside parenthesis.
* stringLiteralsQuantity: number of string literals.
* numbersQuantity: Number literals.
* assignmentsQuantity: 
* mathOperationsQuantity: number of math operations (times, divide, remainder, plus, minus, left shit, right shift).
* variablesQuantity: number of declared variables.
* maxNestedBlocksQuantity: The highest number of blocks nested together.
* anonymousClassesQuantity
* innerClassesQuantity
* lambdasQuantity
* uniqueWordsQuantity
* modifiers: public/abstract/private/protected/native modifiers of classes/methods
 