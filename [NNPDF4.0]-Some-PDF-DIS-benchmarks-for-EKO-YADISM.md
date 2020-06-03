Juan Rojo wrote on 29.05.20, 15:26

As mentioned before at the phone conference, I have collected some past benchmark studies that can be useful when debugging APFEL and assembling/testing its replacement.

* To begin with we have the Les Houches PDF evolution tables, useful to benchmark DGLAP evolution up to NNLO

https://arxiv.org/pdf/hep-ph/0511119.pdf

in particular Table 14 and Table 15, which contain NNLO results in the FFN and the VFN scheme. In this tables one also finds numbers for the case for which muf \ne mur, which is a required feature for the calculation of theory uncertainties.

* Additional benchmark numbers for FONLL-C are provided in the Appendix of the NNPDF2.1 NNLO paper

https://arxiv.org/pdf/1107.2652.pdf

note that back then we only add CC at NLO, hence the benchmarking was done only at the level of FONLL-A 