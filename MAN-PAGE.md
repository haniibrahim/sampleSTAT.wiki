```
NAME
       sampleSTAT - Statistical analysis of univariate data

SYNOPSIS
       sampleSTAT [-hv] [-l CONFIDENCE_LEVEL]  [<DATASOURCE] [>RESULT]

DESCRIPTION
       sampleSTAT provides elementary tests for the evaluation of univariate measurement data that are typically
       recorded by scientists and engineers. These data have to be normally distributed.

       It provides calculations of the range of values and the mean with respect to a given  statistical  confi-
       dence level.

       The following tests will be performed:

       - Arithmetic Mean
       - Sample Standard Deviation
       - Range of Dispersion of Values (stray area of the values)
       - Range of Dispersion of Mean (trust area of the mean)
       - Minimum Value
       - Maximum Value

       Find a description of the tests below.

OPTIONS
       -l CONFIDENCE_LEVEL_(P), --level=CONFIDENCE_LEVEL_(P)
              Statistical confidence level P (95%, 99% or 99.9%):
              P=95    =>   confidence level: 95%
              P=99    =>   confidence level: 99%
              P=99.9  =>   confidence level: 99.9%

       -h, --help
              Print help screen

       -v, --version
              Print version information

       <DATASOURCE
              Redirection of the datasource, e.g. a datafile, to stdin for reading. This option is optional.

              You can omit this option and type the data to stdin instead. When you finished you press CTRL-D.

       >RESULT
              Redirection of the result to e.g. a file. This option is optional. Otherwise sampleSTAT will print
              the result to the screen.

EXAMPLES
       sampleSTAT -l 95 <mydata.dat
       sampleSTAT --level=99 <mydata.dat >results.txt
       sampleSTAT -l 99.9 <mydata.dat
       sampleSTAT -v
       sampleSTAT -vh

INPUT DATA
       Data can be committed via file (redirection to stdin), pipe or keyboard. The format of the data has to be
       1-dimensional  comma-separated-value.  Committed   as  a row vector and the decimal separator has to be a
       point, e.g:

       22.43
       22.45
       22.50

OUTPUT
       Print the results of the perfomed calculations in a table to stdout, e.g.:

        sampleSTAT - Statistics for Sampling Distributions
        ==================================================
        Number of Values            :    6
        Arithmetic Mean             :    10.000000000000000
        Confidence Level            :    95%
        Range of Dispersion (values):    3.6345288507107026E-003
        Range of Dispersion (mean)  :    1.4837901899442333E-003
        Standard Deviation          :    1.4142135605878221E-003
        Minimum                     :    9.9979999999999993
        Maximum                     :    10.002000000000001

   INTERPRETATION
       Write as a result:
       x = 10.000; T = +/-0.0036 for P = 95%; s = +/-0.0014

       Result in words:
       In the given sample distribution 95% of all values are expected between 9.9964 and 10.0036 (range of dis-
       persion  of  the values) but 68% between 9.9986 and 10.0014 (standard deviation). The mean "x" itself can
       spread between 9.9985 and 10.0015 (range of dispersion of the mean) with a probability of 95%.

DESCRIPTION OF THE STATISTICAL RESULTS
       If you are collecting data on a process, it is important to determine not only the location of the  mean,
       but also to look at the variation within the data. If you are, for example, interpreting the results of a
       chemical analysis, you may put much more emphasis on the obtained average value if you know that the  in-
       dividual samples vary only very little in comparison to the mean.

       In  general,  the  spread of a distribution, both in absolute and in relative terms, is a good measure of
       the variability (and hence reliability) of the data. There are several ways to specify the  variation  in
       the  data. sampleSTAT provides you more information of your data as just mean, median and standard devia-
       tion can do.

   Arithmetic Mean (x)
       The arithmetic mean is the best and significant approach to specify an result when it will  used  numeri-
       cally.  For its alone it does not say anything about the quality of the result. An artithmetic mean of 10
       can be generated from both examples below:

       Sample 1  Sample 2
       6         9.999
       8         9.998
       14       10.002
       12       10.000
sampleSTAT(1)                                      sampleSTAT                                      sampleSTAT(1)

NAME
       sampleSTAT - Statistical analysis of univariate data

SYNOPSIS
       sampleSTAT [-hv] [-l CONFIDENCE_LEVEL]  [<DATASOURCE] [>RESULT]

DESCRIPTION
       sampleSTAT provides elementary tests for the evaluation of univariate measurement data that are typically
       recorded by scientists and engineers. These data have to be normally distributed.

       It provides calculations of the range of values and the mean with respect to a given  statistical  confi-
       dence level.

       The following tests will be performed:

       - Arithmetic Mean
       - Sample Standard Deviation
       - Range of Dispersion of Values (stray area of the values)
       - Range of Dispersion of Mean (trust area of the mean)
       - Minimum Value
       - Maximum Value

       Find a description of the tests below.

OPTIONS
       -l CONFIDENCE_LEVEL_(P), --level=CONFIDENCE_LEVEL_(P)
              Statistical confidence level P (95%, 99% or 99.9%):
              P=95    =>   confidence level: 95%
              P=99    =>   confidence level: 99%
              P=99.9  =>   confidence level: 99.9%

       -h, --help
              Print help screen

       -v, --version
              Print version information

       <DATASOURCE
              Redirection of the datasource, e.g. a datafile, to stdin for reading. This option is optional.

              You can omit this option and type the data to stdin instead. When you finished you press CTRL-D.

       >RESULT
              Redirection of the result to e.g. a file. This option is optional. Otherwise sampleSTAT will print
              the result to the screen.

EXAMPLES
       sampleSTAT -l 95 <mydata.dat
       sampleSTAT --level=99 <mydata.dat >results.txt
       sampleSTAT -l 99.9 <mydata.dat
       sampleSTAT -v
       sampleSTAT -vh

INPUT DATA
       Data can be committed via file (redirection to stdin), pipe or keyboard. The format of the data has to be
       1-dimensional  comma-separated-value.  Committed   as  a row vector and the decimal separator has to be a
       point, e.g:

       22.43
       22.45
       22.50

OUTPUT
       Print the results of the perfomed calculations in a table to stdout, e.g.:

        sampleSTAT - Statistics for Sampling Distributions
        ==================================================
        Number of Values            :    6
        Arithmetic Mean             :    10.000000000000000
        Confidence Level            :    95%
        Range of Dispersion (values):    3.6345288507107026E-003
        Range of Dispersion (mean)  :    1.4837901899442333E-003
        Standard Deviation          :    1.4142135605878221E-003
        Minimum                     :    9.9979999999999993
        Maximum                     :    10.002000000000001

   INTERPRETATION
       Write as a result:
       x = 10.000; T = +/-0.0036 for P = 95%; s = +/-0.0014

       Result in words:
       In the given sample distribution 95% of all values are expected between 9.9964 and 10.0036 (range of dis-
       persion  of  the values) but 68% between 9.9986 and 10.0014 (standard deviation). The mean "x" itself can
       spread between 9.9985 and 10.0015 (range of dispersion of the mean) with a probability of 95%.

DESCRIPTION OF THE STATISTICAL RESULTS
       If you are collecting data on a process, it is important to determine not only the location of the  mean,
       but also to look at the variation within the data. If you are, for example, interpreting the results of a
       chemical analysis, you may put much more emphasis on the obtained average value if you know that the  in-
       dividual samples vary only very little in comparison to the mean.

       In  general,  the  spread of a distribution, both in absolute and in relative terms, is a good measure of
       the variability (and hence reliability) of the data. There are several ways to specify the  variation  in
       the  data. sampleSTAT provides you more information of your data as just mean, median and standard devia-
       tion can do.

   Arithmetic Mean (x)
       The arithmetic mean is the best and significant approach to specify an result when it will  used  numeri-
       cally.  For its alone it does not say anything about the quality of the result. An artithmetic mean of 10
       can be generated from both examples below:

       Sample 1  Sample 2
       6         9.999
       8         9.998
       14       10.002
       12       10.000
       5        10.001
       15       10.000

   Confidence Level
       The confidence level is the percentage of times you expect to reproduce an estimate between the upper and
       lower bounds of the confidence interval.

   Number of Values (N)
       The  amount  of single values (N) is a important degree to evaluate the security of the result. N specify
       the measuring expenditure but N itself has no significance to the the result. In both  examples  above  N
       was the same.

   Sample Standard Deviation (s)
       The  standard  deviation is the most informative quantity to specify the statistic quality of a measuring
       procedure. With a probability of 68% the values will stray with +/- s around the mean. But s itself  does
       not say anything about the quality of the result but in combination with n you can calculate the range of
       dispersion.

   Range of Dispersion of Values (T) - stray area of the values
       The range of dispersion of the values is calculated as T = s * t. t is the student factor,  dependent  on
       the statistic security/confidence level P% (95%, 99%, 99.9%) and the degree of freedom f = n - 1. f and t
       are specified in the t-tables. T indicates that P% of all single values - with x as its mean  -  are  ex-
       pected around x + T and x - T. T is the parameter which specify the quality of the raw values.

   Range of Dispersion of Mean - trust area of the mean
       This  parameter  tells how secure the mean is. It indicates the stray area of the mean and not of the raw
       values as T does. The mean will stray with a probability of P% around the mean.

AUTHOR
       sampleSTAT was written by Hani Ibrahim.

BIBLIOGRAPHY
       R. Kaiser, G. Gottschalk; "Elementare Tests zur Beurteilung von MeAdaten", BI  HochschultaschenbA1/4cher,
       Bd. 774, Mannheim 1972.

LICENSE
       GNU Public License Version 3 - <http://www.gnu.org/licenses/>
```