# REST Service for G-language System 

![download](https://user-images.githubusercontent.com/1005880/95556261-030f6700-0a4e-11eb-902f-1cdd38415baf.jpg)

G-language Genome Analysis Environment (G-language GAE) is a set of Perl libraries for genome sequence analysis that is compatible with BioPerl, equipped with several software interfaces (interactive Perl/UNIX shell with persistent data, AJAX Web GUI, Perl API). The software package contains more than 100 original analysis programs especially focusing on bacterial genome analysis, including those for the identification of binding sites with information theory, analysis of nucleotide composition bias, analysis of the distribution of characteristic oligonucleotides, analysis of codons and prediction of expression levels, and visualization of genomic information. Taking advantage of the BioHackathon 2009, we have recently developed REST/SOAP web service APIs for this software system, in order to provide higher interoperability with other programming languages and bioinformatics software tools.

REST interface provides RESTful URL-based access to all functions of G-language GAE, which is highly interoperable to be accessed from other online resources. Here all analysis resource can be accessed through HTTP GET/POST request using unique URI. For example, graphical result of the GC skew analysis of //Escherichia coli// K12 genome is given by [http://rest.g-language.org/NC_000913/gcskew](http://rest.g-language.org/NC_000913/gcskew), and cumulative GC skew analysis is given by [http://rest.g-language.org/NC_000913/gcskew/cumulative=1/](http://rest.g-language.org/NC_000913/gcskew/cumulative=1/). Therefore, biological web sites can embed these analyses simply by linking to these URLs. These URLs gives the graphical results very quickly, but the analysis is done on the server on the fly, and the results are dynamics. This speed is a good example of the high performance of G-language System.

The web service API is already utilized in several software tools, including [a lightweight version of G-language System available at CPAN](https://metacpan.org/search?q=Glite) that functions as a wrapper around the REST services, with minimal number of external modules for easy installation, and with minimal computational resource requirement. A web service for the generation of [interactive and zoomable Chaos Game Representation images](http://link.g-language.org/wiki/cgr) is also available utilizing the REST service.

#### Base URL 
   * [http://rest.g-language.org/](http://rest.g-language.org/)
   * [http://useG.jp/ ](http://useG.jp/ )(this URL forwards to the above)

#### List of available methods 
   * [http://rest.g-language.org/method_list/ ](http://rest.g-language.org/method_list/ ) (analysis methods)
   * **__List of functions as well as available options can be viewed in the [AJAX Document Center](http://ws.g-language.org/gdoc/), which is much more informative for humans.__** Double click on the rows to view detailed documentation.
   * Documentation can be alternatively viewed using the REST service as well. For example, documentation for **gcskew** function can be viewed at [http://rest.g-language.org/help/gcskew](http://rest.g-language.org/help/gcskew)

#### Publication 
  * "G-language genome analysis environment with REST and SOAP web service interfaces", Arakawa K, Kido N, Oshita K, Tomita M, //Nucleic Acids Res.//, 2010, 38 Suppl:W700-705 [(PubMed)](https://pubmed.ncbi.nlm.nih.gov/20439313/).


## genome flatfile access 
#### list of available genomes 
   * [http://rest.g-language.org/organism_list/](http://rest.g-language.org/organism_list/)
### Syntax 

`  http://rest.g-language.org/[genome]/[gene]/[feature]`

#### Genomes (nucleotide composition) 

`  http://rest.g-language.org/[genome]`

#### examples 
  * [http://rest.g-language.org/ecoli ](http://rest.g-language.org/ecoli ) (G-language preset genome)
  * [http://rest.g-language.org/NC_000908 ](http://rest.g-language.org/NC_000908 ) (NCBI RefSeq accession)
  * [http://rest.g-language.org/B619CD](http://rest.g-language.org/B619CD) (G-language REST temporary reference id)
#### Genes 

` http://rest.g-language.org/[genome]/[gene]`

#### examples 
  * [http://rest.g-language.org/ecoli/recA](http://rest.g-language.org/ecoli/recA) (common gene name)
  * [http://rest.g-language.org/ecoli/b2699](http://rest.g-language.org/ecoli/b2699) (canonical gene name / locus tag)
  * [http://rest.g-language.org/ecoli/FEATURE5804](http://rest.g-language.org/ecoli/FEATURE5804) (G-language feature id)
  * [http://rest.g-language.org/ecoli/CDS2646](http://rest.g-language.org/ecoli/CDS2646) (G-language CDS id)
#### features 
<code>
http://rest.g-language.org/[genome]/[gene]/[feature]
</code>
#### examples 
  * http://rest.g-language.org/mgen/metX/gene (gene name)
  * http://rest.g-language.org/mgen/metX/translation (amino acid sequence)
  * [[http://rest.g-language.org/mgen/*/translation]] (amino acid sequence of all genes)
  * http://rest.g-language.org/mgen/product=glucose/product (show function of genes containing "glucose" in the product feature tag)

## file upload 
#### Base URL 
  * [http://rest.g-language.org/upload/](http://rest.g-language.org/upload/)
#### Syntax 
  * POST a file to fileform=file
  * File types are automatically interpreted by the system. Supported formats are: ABI, ACE, ALF, BSML, CTF, EMBL, Entrez Gene, Exp, FastA, FastQ, GCG, GenBank, Phd, PIR, PLN, raw, SCF, SWISS.
#### Return 
  * Returns a unique reference ID for the uploaded file. You can use this ID for the rest of the analysis so that the large file is not transferred over the network.
  * for example, if you received an ID of "B619CD", 
       * [http://rest.g-language.org/B619CD](http://rest.g-language.org/B619CD)(show nucleotide composition statistics)
       * [[http://rest.g-language.org/B619CD/*/translation]] (show amino acid sequences of all genes)
       * http://rest.g-language.org/B619CD/gcskew (gcskew analysis)
## genome analysis methods 

#### list of available analysis methods 
  * http://rest.g-language.org/method_list/gb (data access methods)
  * http://rest.g-language.org/method_list/ (analysis methods)
#### Syntax 
<code>
http://rest.g-language.org/[genome]/[method]/[required input (if any)]/[option1=value]/[option2=value]...
</code>
#### Genome data access examples 
  * http://rest.g-language.org/ecoli/recA/before_startcodon (5' upstream sequence of recA gene, for 100bp)
  * http://rest.g-language.org/ecoli/recA/before_startcodon/200 (same as above, for 200 bp)
  * http://rest.g-language.org/ecoli/before_startcodon/recA (another way for 5' upstream sequence of recA gene)
  * http://rest.g-language.org/ecoli/recA/get_geneseq (nucleotide sequence of recA gene)
  * http://rest.g-language.org/ecoli/get_geneseq/recA (another way for nucleotide sequence of recA gene)
  * http://rest.g-language.org/ecoli/cds (get a list of all feature ids)
  * [[http://rest.g-language.org/ecoli/*/get_geneseq/]] (nucleotide sequence of all genes)
  * [[http://rest.g-language.org/ecoli/get_geneseq/*]] (another way for nucleotide sequence of all genes)

#### Analysis methods examples 
  * http://rest.g-language.org/ecoli/codon_usage (shows the codon table - produces an image)
  * http://rest.g-language.org/ecoli/view_cds (composition around start/stop codons - produces a graph)
  * http://rest.g-language.org/ecoli/genomicskew (GC skew analysis - produces a graph)
  * http://rest.g-language.org/ecoli/gcskew (GC skew analysis - produces a graph)
  * http://rest.g-language.org/ecoli/gcskew/cumulative=1 (cumulative GC skew)
  * http://rest.g-language.org/ecoli/gcskew/at=1/cumulative=1/output=f/ (cumulative AT skew - as csv data)
  * http://rest.g-language.org/ecoli/gcsi (GC Skew Index analysis - single double value)
 

## other methods 

#### list of available analysis methods 
  * http://rest.g-language.org/method_list/
#### Syntax 
<code>
http://rest.g-language.org/[method]/[required input (if any)]/[option1=value]/[option2=value]...
</code>

#### Examples 

  * http://rest.g-language.org/togoWS/C00001 (use togoWS to retrieve data)
  * http://rest.g-language.org/max/1,2,3,4,5 (maximum of given vector)
  * http://rest.g-language.org/help/gcskew (manual of gcskew analysis method)
  * http://rest.g-language.org/help/-g (list of available manual documentations)
  * http://rest.g-language.org/pubmed/G-language (search pubmed with keyword: "G-language")