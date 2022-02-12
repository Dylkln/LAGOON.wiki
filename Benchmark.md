**This benchmark shows the run times of each workflow module depending on the number of transcriptomes. These tests were performed on the [ABIMs](http://abims.sb-roscoff.fr/) cluster using 12 CPUS and 200GB of RAM. The transcriptomes used in the process are part of the [METdb](http://metdb.sb-roscoff.fr/metdb/) dataset**

On the left we have the benchmark, on the right we have the DAG of jobs

<img src="https://user-images.githubusercontent.com/59283578/153202706-33bbdc54-f84b-49aa-9b7a-032255f83563.PNG" width="550" height="400"/> <img src ="https://github.com/Dylkln/EGmnhn/blob/master/test/dag.svg" width="400" height="400"/>

***

### Informations concerning the dataset used for the benchmark

| Number of transcriptomes | Size of transcriptomes | Size of annotations | Number of nodes | Number of alignments |
| --- | --- | --- | --- | --- |
| 10 | 356.4 MB | 306.2 MB | 697 595 | 11 084 465 |
| 50 | 944.2 MB | 842.7 MB | 1 858 261 | 31 121 091 |
| 100 | 1.5 GB | 1.4 GB | 3 039 392 | 50 049 893 |
| 200 | 3.4 GB | 3 GB | 6 767 326 | 120 448 629 |
| 300 | 4.5 GB | 4.1 GB | 9 188 158 | 163 978 625 |
| 450 | 7.4 GB | 6.7 GB | 14 860 977 | 281 239 486 |