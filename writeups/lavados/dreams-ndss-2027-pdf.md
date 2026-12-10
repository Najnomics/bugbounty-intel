# dreams-ndss-2027-pdf

- **Source URL:** https://gruss.cc/files/dreams.pdf
- **Fetched:** 2026-12-10
- **Researcher:** lavados
- **Method:** curl + trafilatura readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---

    DREAMS: Reliable DRAM Bank Addressing
  Function Recovery in Asymmetric Channel Setups
                                 Carina Fiedler1 , Fabian Rauscher1 , Markus Pfeifenberger1
                           Martin Heckel2 , Li-Chung Chiang1 , Florian Adamsky2 , Daniel Gruss1
                              1
                            Graz University of Technology, 2 Hof University of Applied Sciences
{firstname.lastname}@tugraz.at, markus.pfeifenberger@student.tugraz.at, {martin.heckel.2, florian.adamsky}@hof-university.de


   Abstract—Rowhammer attacks and DRAM side channel at-               the specific CPU used, number of DRAM DIMMs, number
tacks require addresses that map to the same DRAM bank. Such          of memory channels, and DIMM sizes installed [4]. Conse-
addresses can be found using undocumented, reverse-engineered         quently, they have to be reverse-engineered for any attack on
DRAM addressing functions. A recent large-scale Rowhammer
study showed that existing reverse-engineering tools fail in about    a new or unknown system configuration.
50 % of real-world setups. These tools assume conventional               A recent large-scale study, reproducing Rowhammer bit flips
setups with a power-of-two number of identical power-of-two-          on 12.5 % of all tested systems, showed that DRAM reverse
sized DIMMs (PTID) but fail on asymmetric non-PTID setups.            engineering remains a practical bottleneck: existing tools fail
   In this paper, we discover that many non-PTID setups fol-          in about 50 % of the tested real-world setups [5]. Existing
low previously unknown conditional DRAM mappings, where
different parts of memory obey different locally valid linear         approaches were developed and evaluated primarily for con-
function sets. We present DREAMS, the first approach to recover       ventional setups with globally consistent address mappings,
DRAM bank addressing functions on non-PTID setups with such           i.e., symmetric setups with a power-of-two number of iden-
conditionally valid function sets. The key novelty is to model        tical power-of-two sized DIMMs [4, 6–8]. This assumption
asymmetric mappings together with the conditions that select          becomes increasingly brittle as commodity systems combine
each function set, instead of assuming one globally valid linear
function set. DREAMS detects bit-inconsistent behavior, i.e., cases   different DIMM capacities, partial channel population, differ-
where the influence of an address bit is not consistent across the    ent ranks per channel, and non-power-of-two module sizes
address space, and uses this signal to infer whether the system       or number of channels. We learned from the authors of the
is PTID or non-PTID. For non-PTID setups, DREAMS recovers             study [5] that around 7 % of systems had such an asymmetric
the region- and channel-specific function sets and their selection    setup 1 . Cloud providers commonly use asymmetric setups2 ,
conditions, and verifies the resulting conditional mapping entirely
in software. For overlapping functions, DREAMS uses SAT con-          e.g. full DIMM population of 12 channels. Investigating within
straints to model interactions between multiple candidate bits si-    our own institution, we learned that off-the-shelf laptops are
multaneously, allowing the analytical recovery pipeline to handle     commonly sold with different-sized DIMMs. In fact, many
functions that share bits. We evaluate DREAMS on 19 non-PTID          laptops have a soldered DIMM and an additional slot, often
DIMM configurations across 6 Intel and AMD DDR4/DDR5                  equipped with another different-sized DIMM. Additionally,
systems, recovering mappings with up to 3 conditional function
sets selected by address cutoffs and channel functions. We show       given the current state of RAM availability and pricing, we
that these reverse-engineered functions provide security-critical     believe both consumer- as well as corporate- and cloud-
DRAM-bank information, e.g., for Rowhammer attacks, DRAM              compute infrastructure is getting significantly more likely
isolation mechanisms, and side-channel attacks.                       to employ whichever DIMMs are available, not necessarily
                      I. I NTRODUCTION                                caring about keeping setups symmetric or optimal. Conse-
                                                                      quently, a significant class of asymmetric setups remains out
  Rowhammer is a reliability and security issue in modern
                                                                      of reach for existing reverse-engineering tools, limiting both
DRAM, where bits in memory are corrupted [1]. Attackers
                                                                      Rowhammer-style security evaluations [5, 9, 10] and benign
can exploit this issue from software by accessing memory lo-
                                                                      DRAM-aware uses such as bank partitioning or memory-
cations within a single DRAM bank at a high frequency [2, 3].
                                                                      placement optimizations [11–13].
Whether memory locations map to the same bank depends
                                                                         Symmetric setups with a power-of-two number of identical
on DRAM addressing functions, which select banks based
                                                                      power-of-two sized DIMMs (PTID) use a set of linear func-
on physical address bits. These functions are undocumented
                                                                      tions that are valid for the whole physical memory, making it
on most systems and can, among other things, depend on
                                                                      an ideal scenario for reverse engineering. Outside of this ideal
                                                                      scenario, the CPU has to account for a wide range in DIMM
                                                                      numbers, types, and sizes, which could be mixed and matched
                                                                        1 However, they had the concern that there may be a selection bias since

Network and Distributed System Security (NDSS) Symposium 2027         the study did not attempt to model precise market share distributions.
22–26 March 2027, Seoul, Republic of Korea                              2 We learned this from discussions with Cloudflare employees. Most likely
ISBN 978-1-970672-09-1                                                other cloud providers similarly use asymmetric setups.
https://dx.doi.org/10.14722/ndss.2027.230177
www.ndss-symposium.org
by the system builder. We refer to these asymmetric setups as                         Row
                                                                                                        Rank
                                                                                                               Bank
                                                                                                                       Column
                                                                                                                                      Cache line
non-PTID. In these scenarios, using only globally valid linear
functions is not sufficient to correctly select DIMM, channel,          32      ...         20 19 18 17 16 15 14 13      ...    7 6 5     ...   0
and bank. Consequently, none of the existing tools successfully
                                                                             BA2            ⊕                                   Channel
recovers non-PTID mappings.                                                  BA1                ⊕
   In this paper, we present DREAMS, DRAM Reverse En-                        BA0                    ⊕
gineering for Asymmetric Memory Setups, the first approach
to reliably recover DRAM bank addressing functions on non-             Fig. 1. Example address mapping of a physical address to a 3-bit bank number
PTID setups with certain properties. We discover that memory           on Sandy Bridge, reverse-engineered by Seaborn [14], resulting in the follow-
                                                                       ing addressing functions: BA2=0x11000, BA1=0x88000, and BA0=0x44000.
controllers can use previously unknown conditional DRAM                Usually, the addressing functions are displayed in hexadecimal, indicating
mappings, where locally valid functions are selected based             which bits need to be XORed.
on address ranges or the output of global functions. This
introduces non-linearity while still relying on linear functions
within each region.                                                     • We extend software-based DRAM addressing verification
   The key novelty of DREAMS is to model asymmetric                       to non-PTID setups and evaluate DREAMS on 16 systems,
mappings together with the conditions that select each function           comparing against 7 state-of-the-art recovery tools and
set, instead of assuming one globally valid linear function               reliably recovering 19 non-PTID configurations.
                                                                        • We quantify the security impact of correct non-PTID
set. For example, in a mixed-size setup, the same address-
bit difference can indicate a same-bank different-row (SBDR)              mappings for Rowhammer and DRAM isolation, demon-
relation in one address region, but not in another region where           strating a DRAM row-buffer covert channel reaching
a different function set applies. DREAMS treats this bit-                 299 ± 36 kbit/s true capacity.
inconsistent behavior as a signal instead of noise: it uses it                   II. BACKGROUND AND R ELATED W ORK
to detect that no single global function set is sufficient, to           In this section, we discuss background on DRAM and
derive the address ranges or channel conditions under which            DRAM bank addressing, and related work on reverse-
each function set is valid, and to recover the corresponding           engineering DRAM addressing functions.
function sets. Since a conditional mapping is only useful if
both the functions and their selection conditions are correct,         A. DRAM Organization
DREAMS also extends software-based verification from PTID                 The fundamental unit of memory is the cell, consisting
setups to conditional non-PTID mappings. Finally, for systems          of a capacitor that stores a single bit of charge and a
with overlapping functions, DREAMS encodes the consistency             transistor that acts as a switch [21, 22]. These cells are
constraints between measured bit tuples as a SAT problem,              organized into rows and columns, forming a bank. A DRAM
allowing the analytical recovery pipeline to recover functions         chip comprises multiple banks and resides on a Dual In-line
that share address bits.                                               Memory Module (DIMM), which is divided into two sides,
   We evaluate DREAMS with 7 state-of-the-art DRAM bank                or ranks. To parallelize memory requests, multiple DIMMs
function recovery tools on 15 systems with power-of-two iden-          can be distributed across different channels. Notably, DDR5
tical DIMM configurations. DREAMS consistently produces                introduces subchannels directly on the DIMM [23].
correct functions across 10 runs on all systems with an average           During a read operation, an entire row is loaded into a row
runtime of 22.1 s, comparable to the fastest prior runtime,            buffer, enabling faster subsequent accesses. However, because
while the best existing tool recovers correct functions on only        DRAM reads are destructive, the memory controller must
3 systems and reaches only 23.2 % average correctness. We              write the row buffer content back before it can activate a new
successfully recover conditional bank addressing functions on          row. Consequently, frequent switching between rows within
19 non-PTID DIMM configurations across 6 different systems.            the same bank causes row conflicts, which incur higher latency
We demonstrate DREAMS’s security impact with a DRAM                    than accessing rows in different banks, each having its own
row-buffer covert channel on a non-PTID system configuration           row buffer (row hits). To mitigate this, the memory controller
reaching a peak true capacity of 299 ± 36 kbit/s. We make              applies addressing functions to physical memory addresses
DREAMS publicly available to the research community.                   to scatter the seemingly contiguous physical memory across
   In summary, we make the following main contributions:               the available DRAM chips to maximize parallelism. Hence,
  • We present DREAMS, the first approach to reliably recover          for every DRAM cell, there is a combination of addressing
    DRAM bank addressing functions on non-PTID and PTID                functions that narrow the selection down to the corresponding
    setups, by detecting bit-inconsistent behavior, recovering         memory controller, channel, DIMM, rank, bank, row, column
    region- and channel-specific function sets, and handling           and thereby the single capacitor storing a single bit. Map-
    overlapping functions via SAT solving.                             ping schemes vary across specific hardware and hardware
  • We uncover and systematize conditional DRAM address-               configurations and they are usually not publicly documented.
    ing on non-PTID setups, where mixed topology, mixed ca-            While parallelism is beneficial for performance, observable
    pacity, and non-power-of-two DIMM setups select locally            contention in parallelized systems can be exploited by attack-
    valid linear function sets instead of one global mapping.          ers to mount attacks such as side-channel attacks [4].



                                                                   2
                                                                           TABLE I
                                       L IMITATIONS OF S TATE - OF - THE -A RT DRAM F UNCTION R ECOVERY W ORKS .
                                      = S UCCESS . #= S TRONG PARTIAL S UPPORT. G  #= PARTIAL S UPPORT. #= FAILURE .
                                                     Non-PTID   PCI Reclaim   Reliable Threshold   No Pure    Pure Bank   Function
                               Tool
                                                      Setups      Offset           Detection       Row Bits   Functions   Overlap
                               DRAMA [4]                #           #                 #
                                                                                      G
                               Xiao et al. [6]          #           #                 #               #          #           #
                               DRAMDig [7]              #           #                 #
                                                                                      G               #
                               Helm et al. [8]          #           #
                               Frigo et al. [15]        #           #                 #
                                                                                      G               #
                               AMDRE [16]               #           #                 #
                                                                                      G
                               Marazzi et al. [17]      #           #                 #
                                                                                      G
                               DARE [9]                 #           Ga
                                                                    #                 G
                                                                                      #
                               Knock-Knock[18]          #           #                 #
                                                                                      G
                               Chen et al. [19]         #           #                 #
                                                                                      G                                      #
                               Sudoku [20]              #           #                 #
                                                                                      G
                               DREAMS (ours)            #                             #
 a While their full approach to determine the PCI reclaim offset is still valid on modern machines, Intel Xeons
   do not follow the assumption about Intel devices and the read from /proc/iomem does not yield the correct
   offset.


B. DRAM Bank Addressing                                                            attacks. The first approach to generically reverse-engineer
   Addressing functions can be represented as 3 components:                        DRAM addressing functions was presented only afterward by
a function to map a physical address to a specific row index                       Pessl et al. [4] with DRAMA, a software-only approach vali-
(row addressing function), a function to map a physical address                    dated by physical measurements on the DRAM bus. Pessl et al.
to a specific column (column addressing function), and a                           [4] use a timing side channel of high-latency row conflicts to
function to map a physical address to a specific bank (bank                        identify addresses that map to the same bank. Based on the
addressing function). Prior work exploited row conflicts, where                    observed timings, they grouped randomly selected addresses
two memory accesses hit the same bank but different rows                           into bank sets. They then brute-forced linear XOR functions,
(SBDR), as a side channel [4], and a high frequency of row                         accepting a candidate as valid if it partitioned the addresses
conflicts as a means to trigger the Rowhammer effect as a                          into the same bank sets as the timing measurements.
fault attack [1, 2]. All of these attacks rely on the ability                         Many future works built on this approach, improving re-
to determine which addresses map to the same bank, which                           liability and runtime, and extending it to other platforms.
is determined by the bank’s addressing functions. A bank                           Wang et al. [7] proposed DRAMDig, a knowledge-assisted
addressing function is a bit mask that is applied to the physical                  approach for reverse-engineering DRAM addressing func-
address. The masked bits are XOR-ed to produce one output                          tions, that gathers information about the DRAM layout from
bit of the bank index. Addressing n distinct banks requires                        software to achieve a more targeted and efficient approach.
log2 (n) separate linear addressing functions over GF (2) (one                     Frigo et al. [15] presented many-sided hammering, an ap-
for each bit of the bank index). Two addresses map to the                          proach to bypass the TRR mitigation deployed on DDR4
same bank if they agree in the bank index. Figure 1 shows                          DIMMs. In their tool suite, they also included a slightly
an example of a typical addressing schema on Sandy Bridge.                         improved version of reverse-engineering method by Pessl et al.
For example, the bank function 0x11000 details that bit 16 and                     [4]. Heckel et al. [16] improved the measurement and grouping
bit 20 of the physical address are XOR-ed together to produce                      procedures in their tool AMDRE, enabling partial function
one bit of the bank index. A single set of linear functions is                     recovery restricted to 2 MB huge pages on AMD systems.
not sufficient in some non-PTID DIMM configurations, e.g.,                         Jattke et al. [9] fully extended this function recovery approach
when the number of banks is not a power of two. We discuss                         to AMD systems enabling the first Rowhammer attacks on
this case in Section III.                                                          AMD devices. Their tool DARE takes a fixed reclaim offset
                                                                                   into account, which is determined via proc/iomem, and
C. Reverse-Engineering DRAM Addressing functions                                   shifts addresses accordingly before applying DRAM address-
   These DRAM addressing functions can be used for better                          ing functions. Marazzi et al. [17] extend the methodology by
targeted Rowhammer attacks [4, 9, 10, 24–26] but also for                          Heckel et al. [16] to RISC-V CPUs.
performance optimization [27–29]. Since Intel did not publish                         In contrast to previous work, Helm et al. [8] used perfor-
these addressing functions at all and AMD only until microar-                      mance counters rather than timing differences. As a result, they
chitecture 16h [30], the research community proposed numer-                        achieved significantly lower error rates and greater stability,
ous approaches [4, 6–9, 16–20] to reverse-engineer DRAM                            but at the cost of requiring performance counters, which limits
bank addressing functions. DRAM addressing functions are                           their applicability. Wi et al. [20] proposed an approach for
often reverse-engineered via side channels, such as timing                         semantic DRAM addressing function reverse-engineering, e.g.,
differences between row conflicts and their absence.                               detecting which specific DRAM component a function targets.
   Seaborn and Dullien [24] were the first to use DRAM                             They utilized two previously unknown timing side channels
addressing functions in a security context, showing that an                        for this: latency induced by refresh operations and timing
adversary can use these to mount double-sided Rowhammer                            differences arising from consecutive memory accesses.



                                                                               3
          PTID: same topology, same size                same topology, mixed size             mixed topology, mixed size
                                                                                                                                                Single rank
 (a)                                                 (c)                             (e)
                                                                                                                                                Dual rank
         Channel A             Channel B                   Channel A Channel B                   Channel A       Channel B                      Channel
                                                                                                                                                Cutoff
 (b)                                                 (d)                             (f)

        3 DIMMs, same topology, same size               mixed topology, same size 3 identical DIMMs, mixed topology, mixed size

        (a). Global function set domain                                                 (b). Conditional function sets

                Fig. 2. Function set domains in PTID and non-PTID dual-channel setups. Colors indicate distinct function set regions.



    In contrast to the bucket sorting approaches, Xiao et al. [6]            timing distributions of a large number of random addresses,
measured the row-conflict side channel on pairs of addresses                 but this is not always reliable. Other tools, such as Xiao et al.
that differ only in specific bits. They used a graph-based                   [6], rely on hardcoded thresholds, which are also not suitable
algorithm to identify and analyze the impact of individual                   for automated end-to-end Rowhammer attacks and can easily
row and bank bits to recover simple addressing functions.                    be misconfigured. Heckel et al. [5] automated this step for
Chen et al. [19] extend the approach by Xiao et al. [6] to                   multiple tools, which again may suffer from reliability issues.
systems without pure row bits, bits that only impact the row                 Non-existence of Pure Row Bits. DRAMDig [7] implicitly
index but not the bank selection. First, they identify all row               assumes the existence of pure row bits in the physical address,
bits via pairwise testing, then they identify the remaining bank             which are bits that only influence the row index and not the
bits and finally the bank functions by toggling multiple bits                bank index. Their physical address selection algorithm uses the
at once. Plin et al. [18] utilized a linear algebraic model                  determined pure row bits to reduce the search space. However,
over the finite field GF(2) to identify DRAM addressing                      their implementation does not simply fall back on random
functions. They reached a significant speedup compared to                    address selection in the entire address space in the absence
previous approaches, reverse-engineering addressing functions                of pure row bits but rather fails entirely [19]. Overlapping
on a system with 500 GB of DRAM in a few minutes.                            Functions. While Chen et al. [19] address the issues of
    Heckel et al. [5] demonstrated in a large-scale Rowhammer                the absence of pure row bits and the presence of pure bank
study on more than 800 devices that a failure to reverse-                    functions in Xiao et al. [6], we found that their approach fails
engineer correct addressing functions is one of the largest                  to recover function sets where bits occur in multiple bank
factors hindering Rowhammer attacks in practice. Given more                  functions (see Section VII).
reliable reverse-engineering, they extrapolated that the number                 While Gerlach et al. [31] proposed an approach to reverse-
of affected devices in the wild might even double from 12.5 %                engineer non-linear microarchitectural hash functions and
to 25 %. In fact, more than 10 % of devices in their data set                their approach should be applicable to DRAM functions as
had memory setups that have not been discussed in any prior                  well, they only reverse-engineered linear DRAM addressing
work on DRAM function reverse-engineering.                                   functions, not non-linear ones, potentially as such non-linear
    Table I shows an overview of the limitations of state-                   functions were not encountered in any memory setup.3 Hence,
of-the-art DRAM function recovery methods. We categorize                     currently, there is no approach to reverse-engineer DRAM
their failure reasons into five categories: Non-PTID Setups.                 addressing functions that do not follow the idealized PTID
Prior approaches were designed for setups with a power-of-                   model assumed in prior tools, which is a valid assumption for
two number of identical power-of-two sized DIMMs (PTID).                     most systems but is not for a still significant number of systems
Therefore, all prior tools fail on non-PTID setups, e.g., a non-             in the wild, as evidenced by the data sets by Heckel et al. [5].
power-of-two DIMMs, that do not result in linear mapping
                                                                                In this work, we also focus on reverse-engineering bank
functions that are valid throughout the entire physical address
                                                                             addressing functions, as they are the most relevant for attacks
space. Address Space Offsets. While Jattke et al. [9] iden-
                                                                             and the most complex to reverse-engineer. In particular, we
tified simple PCI reclaim offsets as a source of non-linearity,
                                                                             tackle the remaining open problem of reverse engineering the
many tools do not consider these constant offsets in prac-
                                                                             bank addressing function in non-PTID setups that cannot be
tice. This again leads to a failure to reverse-engineer correct
                                                                             addressed via a single set of linear mapping functions.
functions on many systems, as a simple address offset breaks
GF(2)-linearity. Threshold Determination. Most approaches
rely on a threshold to distinguish row hits from row conflicts,
                                                                                3 We also did not encounter any such systems that directly use non-linear
which can be difficult to determine and can lead to incorrect
                                                                             functions, leading to our hypothesis that commodity-off-the-shelf systems do
function recovery if the threshold is not set correctly. Most                not use non-linear functions directly, but rather use linear functions in a non-
tools try to automatically determine the threshold based on the              linear way, e.g., by applying them conditionally.




                                                                         4
III. DRAM A DDRESS F UNCTIONS IN N ON -PTID S ETUPS                          1         Identify bank bits (low latency under single-bit RA-SBDR test)

   In this section, we present our insights on how DRAM                                                                                                                     threshold

functions index non-PTID dual-channel setups, where each
                                                                                   21 20 19 18 17 16 15 14 13 12 11 10                              9        8    7    6
channel contains a power-of-two number of DIMMs of identi-
                                                                                                  Bank bits: 7, 8, 9, 12, 13, 14, 15, 16, 17, 18, 19, 20
cal size and rank. We categorize setups based on whether both
channels contain the same total amount of memory (same size)
or double the amount of memory (mixed size) and whether                      2         Pairs with high latency under pairwise RA-SBDR test → bit groups
the combined number of ranks and banks in the channels
                                                                                                                         8         9
agree (same topology) or not (mixed topology). Same-size and                       7       14          17     20                              15        16        18       19
same-topology setups can be addressed with a single set of                                                               12        13
                                                                                 {7, 14} 7→ 7      {17, 20} 7→ 17                                       singletons
linear DRAM addressing functions that holds globally for                                                             {8, 9, 12, 13} 7→ 8
all addresses (see Figure 2a). In all other setups, different
sets of addressing functions hold for distinct sets of physical
                                                                             3         Find n-tuples with high latency under RA-SBDR test
addresses (see Figure 2b). Systems with mixed-size setups
utilize an address cutoff to choose between address function                            independent:
                                                                                                                                             15                            16
sets. For mixed-topology setups the channel function chooses                           7          17
                                                                                                                                                             8
between different address function sets. We present full details                   7 ⊕ 14        17 ⊕ 20                                     18                            19
of our findings in Section VI. More complex setups cannot be
modelled by these binary selection conditions across channel                                                        tuples that cancel:      (8, 15, 18)         (8, 16, 19)
and/or region cutoff. Hence, size or topology differences
beyond factor 2, non-power-of-two number of channels, non-
                                                                             4         Encode tuples as SAT constraints
power-of-two sized DIMMs and different DIMMs within chan-
nels remain outside of the scope of this paper. We hypothesize                                                                                      SAT solver
that our methodology could be extended to iteratively identify                   Cancellation property:
nested selection conditions and linear addressing function sets                  n bits cancel each other iff every bank
                                                                                 function contains an even number of these bits.         15 ⊕ 18        16 ⊕ 19         8 ⊕ 15 ⊕ 16
in some of these more complex setups (see Section IX).
                         IV. DREAMS
                                                                             5         Combine final functions                          8 7→ 8 ⊕ 9 ⊕ 12 ⊕ 13
   In this section, we present DREAMS, a reliable DRAM
recovery approach in both PTID and non-PTID DIMM con-                            7 ⊕ 14       17 ⊕ 20       15 ⊕ 18        16 ⊕ 19         8 ⊕ 9 ⊕ 12 ⊕ 13 ⊕ 15 ⊕ 16
figurations. First, we explain our generic approach to recover
linear addressing function sets including improved threshold               Fig. 3. Overview of DREAMS. We analyze bit influence via timing mea-
                                                                           surements on address pairs that differ in n = 1, 2, 3, 4 bits. Based on this we
selection, an extension to the same-bank different-row (SBDR)              construct bank bit groups and resolve dependencies between bit groups via a
test to avoid misclassification and a SAT solver approach to               SAT solver.
correctly handle function overlap. Then, we outline the steps
to extend our approach to non-PTID setups based on bit-
                                                                                                                                 1
inconsistent behavior detection and address range restrictions.            observing at least one row conflict 1 − (1 − #banks        )n may
                                                                           require measuring thousands of addresses. Even then, it is
A. Recovering Linear Functions                                             difficult to distinguish a distribution with higher execution time
    DREAMS utilizes the known row conflict timing side chan-               from random noise-induced delays.
nel [4] of existing tools, but replaces the exponential function              To minimize the number of addresses we need to test
brute-forcing with an efficient bottom-up algorithm that iden-             while still guaranteeing the observation of row conflicts, we
tifies the role of individual bits or bit tuples, following the line       select addresses strategically. Some architectures use (typically
of work of Xiao et al. [6] and Chen et al. [19]. The novelty of            higher) address bits as pure row bits, meaning that they impact
this linear recovery approach is the combination of structured             the row selection but not bank selection. On these systems,
address-pair selection, automatic pure-row-mask construction,              measuring an address pair that differs in a single bit position
and SAT-based merging of bit groups, which allows DREAMS                   n for all n ∈ [6, log2 (TOM)] where TOM denotes the total
to recover overlapping linear functions reliably without falling           amount of memory, guarantees the observation of some row
back to exhaustive search. DREAMS is structured as follows:                conflicts. To be more precise, we observe row conflicts for all
Threshold Detection. To exploit the row-conflict timing side               bit positions that are pure row bits. On some newer Intel and
channel, it is necessary to determine a threshold distinguish-             AMD architectures, all bits that affect the row index are also
ing row conflicts from row hits. Prior works determine this                used in bank-addressing functions, i.e., there are no pure row
threshold by measuring the access times of a large number                  bits. Hence, the access time of address pairs differing by a
of randomly selected address pairs, i.e., probabilistically both           single bit always indicates a row hit. To ensure row conflicts
fast row hits and slow row conflicts. Since modern systems                 on these systems, we need to test address pairs that differ
can have hundreds of banks, ensuring a high probability of                 in two bits. We can observe row conflicts for an address pair



                                                                       5
                                                                          different bank        same bank

            150
                                                                  103                  discard threshold                   104
    Count




                                                          Count




                                                                                                                   Count
            100                                                   102
             50                                                                                                            102
                                                                  101
              0                                                   100                                                      100
                  400      450      500     550     600             400        600             800         1,000                 600   700       800    900
                                 Cycles                                              Cycles                                            Cycles

                        (a) S02 (only single-bit)                                    (b) S05                                           (c) S11

Fig. 4. Median of address pairs with single- and double-bit differences. Color indicates classification as same bank or different bank according to the recovered
bank functions. Note that the same bank category contains both row hits and row conflicts. The dashed line marks a suitable threshold.



that differs in exactly two bits iff every bank function contains                      and DDR5 PRAC/RFM can introduce additional tracking or
either none or both bits, and at least one of the bits impacts the                     refresh activity, and prior work has shown that defense-induced
row index. We refer to these pairs as pure row pairs, based on                         latency is large enough to form covert and side channels [32].
the concept of ”borrowing an inital SBDR state” by Chen et al.                         Related DRAM timing work also shows that refresh-induced
[19]. While each bit individually impacts the bank selection,                          latency is observable from software [20]. Similarly, ECCploit
if both are toggled, the bank selection remains unaltered.                             exploits the timing difference introduced by ECC correc-
   DREAMS automatically determines if the system uses pure                             tion [33], and correction, retry, or other memory-controller
row bits by testing address pairs that differ in each single                           mechanisms could manifest as high-latency outliers even for
bit position n ∈ [6, log2 (TOM)] based on the approach by                              address pairs that do not map to the same bank. This motivates
Xiao et al. [6]. We measure several address pairs for each                             the introduction of an additional noise threshold above the
bit position, taking the median over repeated measurements                             main row-conflict distribution to discard these measurements.
to improve noise resistance. If we observe two distinct timing                         Construct Pure Row Mask. The recorded timings from the
levels, we identified the threshold. Otherwise, we repeat the                          threshold detection allows us to identify pure row bits or pure
measurements for bit position pairs (n, m) ∈ [6, log2 (TOM)]2 .                        row pairs based on timings above the threshold. We collect
Besides guaranteeing row conflicts, grouping address pairs by                          these bits in a pure row mask that allows us to create an
bit differences allows us to take the median across several                            SBDR state for all remaining measurements in the algorithm.
address pairs, since either all or no address pairs with the                           In the presence of pure row bits, the pure row mask simply
same bit difference must cause row conflicts on PTID setups,                           contains all identified pure row bits. With pure row pairs, we
thereby significantly improving stability. However, our struc-                         need to be more selective. We define a (bank) bit group as
tured address selection removes the probabilistic row-conflict                         a set of bits that occur in exactly the same bank addressing
vs row-hit ratio of random addresses, which prior work uses                            functions. Since pure row pairs appear in precisely the same
to detect the correctly sized row-conflict distribution. While                         bank addressing functions, we group the corresponding bits
our method makes it significantly easier to detect distribution                        into the same bit group. Pairs with shared bits are added to
valleys, choosing the correct valley and orientation of the                            the same bit group. From each resulting bit group we only add
threshold towards the edges of the valley remains non-trivial.                         the largest possible even number of bits to the pure row mask,
   Figure 4 shows the resulting median timings for bit dif-                            ensuring that all elements of the pure row mask cancel each
ferences on three test systems. Note that the blue same bank                           other out collectively. Hence, applying the pure row mask to
category includes row hits on the same bank as well as row                             an arbitrary address produces an SBDR address.
conflicts. Since Intel Core i9-9900K (S02) has pure row bits,                          Identify Bank Bits. Figure 3 visualizes all remaining steps.
we observe a large fraction of high-latency row conflicts. A                           Timings below the threshold indicate that the corresponding
large margin clearly separates the row-hit and row-conflict                            bit is either a column bit, i.e., not involved in neither row nor
distributions. On the other two systems without pure row                               bank selection (row hit on the same bank) or a pure bank bit
bits (log-scaled), we observe lower peaks for high-latency                             (row hit on a different bank). To distinguish these two cases
row conflicts compared to the peaks of different bank row                              we repeat the measurements on single bit position toggles, but
hits. However, the blue distributions for row hits on the same                         toggle all bits in the pure row mask in addition. We call this
bank and row conflicts show similar peaks, indicating that our                         a single-bit row-assisted SBDR test (RA-SBDR). By forcing
address selection approximates an equal distribution across                            a different row, a low timing uniquely identifies a bank bit,
these categories. On Intel Core Ultra 7 155H (S05), we observe                         while column bits produce a high timing. Combining all bits
a significant number of high-latency row hits on different                             in pure bit pairs and all bank bits identified in this step, we
banks. We cannot determine the root cause based on these                               have identified all bits that impact the bank selection.
timing traces alone, but one plausible explanation is occasional                       Bank Bit Groups. We assign each bit to a bank bit group
interference by platform- or DRAM-internal reliability mech-                           based on a pair-wise RA-SBDR test of the test bit and a
anisms. For example, Rowhammer mitigations such as TRR                                 representative bit from the bank bit group. The representative



                                                                                   6
bit can be any bit of bank group. This means that we toggle                To recover bank functions, we model our constraints in
the test bits and any bits in the pure row mask with one                Z3 [34]. We initially restrict the number of resulting functions
exception: If the representative bit appears in the pure row            to 2 and increase it until we can satisfy all constraints:
mask, we would toggle it twice. Hence, if this is the case we             • Each function is required to include an even number
temporarily remove the representative bit and a second element              (possibly 0) of bits from every tuple.
from its bit group from the pure row mask. This ensures that              • For each inverse tuple there has to be at least one function
the pure row mask still does not impact the bank selection.                 which includes an odd number of bits from this tuple.
If we observe a high timing, the bits appear in precisely the             • Each function must contain at least 1 bit.
same bank functions, and we add the bit to the bank bit group.            • Each bit within a tuple must be used by at least 1 function.
Due to the transitivity of the XOR operation, it is sufficient to                                                            4
                                                                          • Each bit can occur in maximum 2 functions.
test against a single element from each bank bit group. If a bit           On most systems, we can fully model the correct functions
shows low timings with all existing bit groups, it forms a new          with tuples of size 3. During testing, we only found a single
bank bit group. Identifying (pure) row bits, identifying all bank       system that requires tuples of size 4. The functions on this
bits and finally forming bank bit groups roughly correspond             system demonstrate a large amount of overlap with all func-
to the three steps in the algorithm by Chen et al. [19].                tions containing bits that occur in several functions. We did not
n-Tuples. If all bank bits only occur in a single function,             observe any systems requiring tuples larger than 4 to be able
the bank bit groups constitute the final bank addressing                to fully define the correct functions. Despite this, we are still
functions. However, if bits appear in several functions there           able to handle such systems, by collecting larger tuple sizes
are dependencies between the bank bit groups that are not               in case the functions are underdefined. Furthermore, testing
apparent from the pairwise testing in the previous step. Our            higher-order tuples is cheap, since the number of combinations
evaluation Section VII shows that most setups are addressed             of the tuples decreases exponentially with the size.
with overlapping functions. Handling these cases correctly is              Since, conflict-based bank function recovery does not assign
the major distinction of our work from the methodology by               an order to the banks, there are equivalent bank function sets
Chen et al. [19]. For example, if function A contains bit 15            that produce identical conflict behavior. We choose the SAT
and 18 and function B contains bit 8 and 15, pairwise testing           solver function assignment that uses the lowest combined bit
between either of these bits will cause fast timings. However,          sum 5 . Finally, we expand each occurrence of a representative
if we toggle all three bits (8, 15, 18) in an 3-tuple RA-SBDR           bit in the SAT solver function results to its full bit group.
test, the outputs of both functions remain unaltered resulting          Combined with all independent bit groups, we obtain the final
in a slow row conflict. We detect the dependencies between bit          bank addressing functions.
groups via n-tuple RA-SBDR tests on their representative bits.          Precise Address Selection. Some existing tools, such as
If we observe high timings, the tuple indicates a dependency            DARE [9], rely on 1 GiB huge pages, which are not suitable to
between the bit groups, i.e., single bit toggles from each bit          map the entire physical address range, since they are reserved
group cancel each other in all bank functions. If we observe            at boot time. To enable access to arbitrary physical memory
low timings, the corresponding bits do not cancel each other.           addresses, we map 2 MiB pages and modify page frame num-
We call these low-latency tuples inverse tuples. Bank bit               bers with PTEditor [35] to map our target addresses. 2 MiB
groups that do not have any dependencies on other bit groups,           huge pages are supported on a wider range of systems [36]
i.e., whose representative bit does not appear in any tuples,           and reduce the noise due to less TLB contention with standard
constitute final bank addressing functions. We refer to these           4 KiB pages. By modifying only the page frame numbers, we
bank bit groups as independent bank bit groups.                         also ensure that the mapping is identical across different tested
Merging Bank Functions. Next, we determine the minimum                  physical addresses, preventing potential timing differences due
set of functions that satisfies the information provided by the         to different mappings. We incorporate the findings from [9],
tuples. Toggling all bits of a tuple caused a high timing,              adding a fixed reclaim offset to all addresses above the start of
indicating that two addresses that differ in this tuple map to          the reclaim on AMD systems and, additionally, to all addresses
the same bank. Taking the example of tuple (8, 15, 18), this            below 4 GiB on Intel Core systems. However, we discover
means that these bits need to cancel each other in all functions.       that Intel Xeon architectures also follow the same approach
If bit 8 appears in one function, either bit 15 or bit 18 also          as AMD, shifting all addresses above the start of the reclaim.
need to appear in that function to flip the output bit back to          The simplified approach by Jattke et al. [9] to determine the
the same bank. Generalizing, all functions need to contain an           reclaim offset based on the difference between the start of
even number of bits from the tuple so that they cancel each             the primary PCI range as documented in /proc/iomem and
other in the XOR-operation. Conversely, addresses that differ           the 4 GB boundary does not result in consistent functions on
in inverse tuples do not map to the same bank. Hence, when              these machines. Instead, we find that the difference between
toggling all bits of an inverse tuple (8, 15, 16), there needs          the end of the last System RAM range and the 4 GB boundary,
to be at least one function that changes its output bit. For
example, a function that contains just bit 15, but neither bit 8          4 We did not encounter systems where bits appeared in more than two
or bit 16. This is the case when a function contains an odd             functions. If the result was UNSAT, this number could be increased.
number of bits from the tuple.                                            5 This is an arbitrary choice that preferences lower and fewer bits.




                                                                    7
                      Selector Function / Address Cutoff                               With conditionally valid functions, we observe bit inconsis-
                                                                                    tent behavior where the SBDR test produces high timings only
                Channel 1 / Range 1       Channel 2 / Range 2
                                                                                    for a fraction of the address pairs with the same bit differences.
                 Linear Function A         Linear Function A
                                                                                    This can already occur for single-bit differences when a bit’s
                 Linear Function B         Linear Function D
                                                                                    role differs between channels in a way that affects bank or row
                 Linear Function C                                                  indexing. It can also occur for bank bit pairs that appear in
                                                                                    the same functions on channel A, but in different functions
Fig. 5. For same-sized memory ranges with different topologies, a linear XOR
channel function is used to choose between distinct sets of linear functions.       on channel B. The addresses of a pair that demonstrate a
For mixed-sized memory ranges, an address cutoff is the selection condition.        row conflict timing are necessarily on the same bank, and
                                                                                    therefore on the same channel. The row conflict pairs and the
                                                                                    row hit pairs adhere to distinct addressing functions. Hence,
rounded down to the nearest 1 GB, works as a reclaim offset                         we partition the addresses into two sets based on whether
on all four Intel Xeon test systems.                                                they induce row conflicts, with each set representing one
                                                                                    channel. In the remainder of the algorithm we recover the
B. Recovering Non-Linear Functions                                                  addressing functions for each channel separately. However,
                                                                                    this partition only gives us seed addresses for each channel,
   The above approach can reliably recover globally valid                           not a complete channel predicate. Unlike the mixed-size case,
linear addressing functions over GF (2). Non-PTID setups                            we therefore cannot construct arbitrary address pairs within a
with different amount of memory or combined number of                               channel without expensive testing, since we have not recovered
ranks or banks per channel cannot be addressed with a single                        the channel function yet. Instead, we relax the restriction: only
linear function set. To recover the functions in non-PTID                           one address in each test pair must come from the target
setups, we leverage the following insight: Mixed-topology                           channel set. The second address is generated through a bit
or mixed-size configurations exhibit conditions that choose                         toggle and may or may not be in the same channel. If the bit
between different sets of linear bank addressing functions, as                      toggle moves the second address to the other channel, we get
shown in Figure 5. We automatically identify these conditions                       row hit timings, as with any other bank-bit toggle. We then
and recover each set of linear functions separately.                                recover the partial functions per channel, including the channel
Mixed Size. We analyze the DIMM configuration with                                  function, which must agree between the two function sets.
dmidecode. If the system contains different-sized DIMMs                                We recover the channel function before invoking the SAT
in each channel, a cutoff splits the DRAM address space, and                        solver. We first test if any individual bit group already
the two resulting contiguous address spaces use different sets                      constitutes the complete channel function by checking if it
of addressing functions. We identify the size of the lower                          produces a constant output over a channel set. If the channel
channel-interleaved address space as twice the size of the                          function shares bits with the partial functions, we test linear
smaller DIMM. The remaining upper memory region is the                              combinations of bit groups as potential channel functions.
second single-channel address space. In contrast to the non-                        Once identified, we integrate the channel function into the SAT
linearity from the PCI reclaim shift [9], the function sets for                     solver’s constraints. If the complete channel function consists
each region cannot be converted into each other with a constant                     of a single independent bank bit group, no additional solver
offset addition. Hence, we recover the function set of each                         constraint is needed. Otherwise, we constrain the solver to
space separately, restricting the selection of all addresses to a                   produce a function with precisely these bits. If the channel
single region. Since we assume each region to be individually                       function additionally includes independent bit groups, we add
linearly addresseable, this limits us to combinations where the                     their representative bits as singleton constraints, forcing the
larger DIMM is double the size of the smaller DIMM.                                 solver to produce them as separate functions. We then let Z3
Mixed Topology. In a mixed-topology setup, each channel                             recover the remaining functions.
uses different bank addressing functions. Since equally sized
memory regions are fully channel-interleaved, the two memory                              V. V ERIFYING C ONDITIONAL F UNCTION S ETS
regions are not contiguous. As the channel function, i.e., the                         In this section, we present our approach to verify that
condition that chooses between the two function sets, is not                        conditional function sets recovered with DREAMS correctly
initially known, we cannot simply split the physical address                        identify same-bank address pairs, crucial to evaluate the qual-
space by channel before reverse engineering the channel                             ity of the reverse-engineering result. The expected outcome is
function itself. Instead, we initially follow the linear recovery                   a software-only test that detects both incorrect bank functions
approach, but we dynamically detect a mixed-topology setup                          and incorrect function set selection conditions. To perform
at runtime. At first, our addresses are sampled from both                           this verification entirely in software for non-PTID setups, we
channels, so each address pair can either lie entirely on channel                   therefore have to verify both the functions within each set and
A, entirely on channel B, or be split between the channels.                         the conditions that select which set applies to an address.
With globally valid bank addressing functions, SBDR tests on                           Heckel et al. [37] use SBDR tests to verify the accuracy
address pairs that all differ in the same bits produce either                       of the bank addressing functions on PTID setups. First, they
consistently high or low timings.                                                   test what percentage of address pairs classified as same bank



                                                                                8
                                       TABLE II                                                                    TABLE III
                                    T EST SYSTEMS                                            E VALUATED N ON -PTID S ETUP C APABILITIES OF DREAMS.
         ID    CPU                   Architecture      DRAM              DIMMs
                                                                                                 = F UNCTIONS RECOVERED . ⊘= S ETUP NOT AVAILABLE .
         S01   Core i5-7200U         Kaby Lake         DDR4   8 GB 1R + 16 GB 2R                            Same Size      Mixed Size       Same Size       Mixed Size
                                                                                        DRAM       CPU
         S02   Core i9-9900K         Coffee Lake-R     DDR4           2x 8 GB 1R                           Same Topol.     Same Topol.     Mixed Topol.     Mixed Topol.
         S03   Core i5-8265U         Whiskey Lake      DDR4           2x 8 GB 1R
                                                                                                  Intel
         S04   Core i9-13900KF       Raptor Lake-S     DDR5          2x 32 GB 2R        DDR4
         S05   Core Ultra 7 155H     Meteor Lake       DDR5          2x 16 GB 1R
                                                                                                  AMD
 Intel




         S06   Core Ultra 7 265K     Arrow Lake        DDR5          2x 16 GB 1R                  Intel         ⊘a              ⊘a
         S07   Xeon E5-1630 v4       Broadwell-EP      DDR4           2x 8 GB 2R        DDR5
                                                                                                  AMD           ⊘a              ⊘a
         S08   Xeon 4410T            Sapphire Rapids   DDR5          4x 16 GB 1R
         S09   Xeon 4514Y            Emerald Rapids    DDR5          8x 16 GB 1R        a We did not have suitable hardware available to evaluate these setups individually.
         S10   Xeon 6507P            Granite Rapids    DDR5          8x 16 GB 1R         Since our findings for the combined cases on DDR5 were consistent with the
         S11   Threadripper 1920X    Zen               DDR4           2x 8 GB 1R         evaluation on DDR4 systems, we assume DREAMS to be equally applicable to these
         S12   Ryzen 7 7700X         Zen 4             DDR5          2x 16 GB 1R         configurations.
 AMD




         S13   Ryzen 9 9950X         Zen 5             DDR5          1x 16 GB 1R
         S14   Epyc 7313P            Zen 3             DDR4          1x 16 GB 2R
         S15   Epyc 8024P            Zen 4c            DDR5          2x 16 GB 1R
         S16   Epyc 9015             Zen 5             DDR5          1x 16 GB 1R       ate addresses via the selection condition, we infer that the
                                                                                       selection criterion is correct. If the channel function were
                                                                                       incorrect in a same-size mixed-rank setup, the address selec-
according to the test functions actually cause row conflicts.                          tion would still be uniformly distributed across both channels.
This constitutes the initial benchmark of how many row con-                            The maximum number of row conflicts would be achieved if
flicts the test functions produce as a whole. They then remove                         the two function sets only differed in a single function. In
individual addressing functions one at a time and recompute                            that case, when testing correct functions in channel A, two
the accuracy. Removing a correct function halves the initial                           addresses in channel B cause a row conflict with a probability
value, since each bank class doubles in size while only the                            of 50 %. This leads to a combined row conflict probability
original half consists of true same-bank pairs. A function                             of only P (C) = 0.25P (C|both A) + 0.25P (C|both B) +
is therefore only deemed correct if its removal halves the                             0.5P (C|different channel) ≤ 0.25 ∗ 1 + 0.25 ∗ 0.5 + 0.5 ∗ 0 =
accuracy. Since this verification still relies on the row-conflict                     37.5% Using this as an upper bound for incorrect channel
timing side channel, it provides a meaningful consistency                              functions, with several thousand access pairs we can distin-
check instead of claiming physical ground truth. Still, their                          guish this from the near 1 probability of correct addressing
method is limited to PTID setups.                                                      functions with high confidence.
   Addressing functions on non-PTID setups typically have                                 For the selection condition in the mixed-size case, we verify
several conditional function sets, with an address cutoff or a                         the address cutoff up to the precision relevant for random
channel function determining which function set applies to an                          address selection. An address cutoff that is significantly dif-
address. This prevents directly applying the PTID verification                         ferent such as 8 GB instead of 16 GB in a 24 GB setup is
method for three reasons: First, each function set is only valid                       easily detectable. The bottom function set below 8 GB would
in the address space selected by the cutoff or channel function.                       still verify correctly with this incorrect cutoff. The top region
Second, in the mixed-topology case, removing the channel                               would be split into two equally sized regions: one with the
function would not only double each bank class due to a                                correct upper region functions and the mid section where these
missing function, but also invalidate the partial functions by                         functions are incorrect. Assuming again that the two function
changing their applicable address region. Hence, we could not                          sets only differ in a single function, the function set above
expect a clean 50 % accuracy reduction, which is incompatible                          the cutoff has a row conflict probability of at most P (C) =
with prior work. Third, the address cutoff in the mixed-size                           0.5P (C|different region) + 0.25P (C|both < true cutoff) +
setup cannot be verified with the same single-bit precision.                           0.25P (C|both > true cutoff) ≤ 0.5 ∗ 0.5 + 0.25 ∗ 1 + 0.25 ∗
   We solve these challenges as follows. First, we verify the                          0.5 = 62.5%. While this is clearly distinguishable with
functions within each set directly. In the mixed-size case, once                       repeated measurement, a cutoff that is only slightly incorrect,
the cutoff condition is known, we can restrict test addresses                          would require significantly more samples to detect. However,
to their valid ranges, reducing the verification problem to the                        a slight offset to the correct cutoff would only misclassify a
linear case when restricting addresses to each range separately.                       few addresses and therefore, not play a significant role for
In the mixed-topology case, we also consider each function set                         randomly selected addresses across the entire address range.
separately, restricting addresses to the corresponding channel                         Further, in practice we can utilize the heuristic that each
via the recovered channel function. Following the methodol-                            address range is required to be a power-of-two. Overall, this
ogy from Heckel et al. [37], we measure the execution time of                          allows us to detect both incorrect functions within the condi-
random address pairs and check that pairs that agree in all bank                       tional function sets as well as incorrect selection conditions.
addressing functions cause a row conflict. We then remove one
function from the set and test whether the respective address                                      VI. E VALUATION OF N ON -PTID S ETUPS
pairs cause row conflicts in 50 % of cases.                                               In this section, we present and systemize the function sets
   For the selection condition in the mixed-topology case,                             of non-PTID that we reverse-engineered with DREAMS. In
we verify the channel function implicitly. If all conditional                          our analysis, we vary the number of DIMMs, as well as the
function sets verify individually when restricted to appropri-                         size and number of ranks and banks per DIMM and channel,



                                                                                   9
                                                               TABLE IV
 A DDRESSING FUNCTIONS FOR SAME - SIZE , SAME - TOPOLOGY NON -PTID SETUPS WITH 1 FUNCTION SET ON I NTEL C ORE I 9-9900K (S02) AND AMD
                                                       T HREADRIPPER 1920X (S11)
                                                      Setup                                                                                                                  Set
                              S02      2x1R(8 GB) + 1x2R(16 GB)                                 0x4080, 0x4b300, 0x88000, 0x110000, 0x220000, 0x440000
                              S11      2x1R(8 GB) + 1x2R(16 GB)                 0x100, 0x7fec0, 0x111120000, 0x222207ec0, 0x88890000, 0x444408000

                                                               TABLE V
  A DDRESSING FUNCTIONS FOR SAME - SIZE MIXED - TOPOLOGY NON -PTID SETUPS WITH 2 CONDITIONAL FUNCTION SETS ON I NTEL C ORE I 9-9900K
 (S02), AMD T HREADRIPPER 1920X (S11), I NTEL X EON E5-1630 V 4 (S07), I NTEL C ORE U LTRA 7 265K (S06), AND AMD RYZEN 9 9950X (S13)
                          Setup                         Channel                                                       Set 1 [Channel = 0]                                                    Set2 [Channel = 1]
 S02            1x1R(8 GB) + 1x2R(8 GB)                 0xc3300                                      0x4080, 0x48000, 0x90000, 0x120000                          0x4080, 0x88000, 0x110000, 0x220000, 0x440000
 S11            1x1R(8 GB) + 1x2R(8 GB)                  0x100                        0x44450000, 0x111203C0, 0x888A0000, 0x222228000               0x7FFC0, 0x44448000, 0x88890000, 0x111120000, 0x222203C0
 S07            1x1R(8 GB) + 1x2R(8 GB)               0x5555080                                 0x200040, 0x440000, 0x880000, 0x1100000                       0x4000, 0x400040, 0x880000, 0x2200000, 0x1100000
 S06   1x1R(16 GB, 32 banks) + 2x1R(8 GB, 16 banks)    0x49900                       0x4400, 0x8000, 0x10000, 0x22600, 0xa0000, 0x140000                 0x4400, 0x8000, 0x50000, 0x82600, 0x120000, 0x2080000
 S13   1x1R(16 GB, 32 banks) + 2x1R(8 GB, 16 banks)      0x100    0x3e40, 0x42101000, 0x84200200, 0x108400400, 0x210802000, 0x421080800     0x1e40, 0x40000, 0x88880800, 0x111101000, 0x222200200, 0x444400400




while focusing on configurations with identical DIMMs within                                              perspective, the two single-rank DIMMs are equivalent to one
each effective channel. Each channel contains either the same                                             double-sized dual-rank DIMM.
or double the amount of memory and either the same or                                                        More precisely, dual-channel non-PTID setups can still
double the number of banks and ranks. Our approach relies                                                 exhibit globally valid bank addressing functions if 1.) each
on linear function selectors and address cutoff conditions.                                               channel contains a power-of-two number of DIMMs of iden-
While our evaluation is restricted to dual-channel setups,                                                tical size and rank, 2.) the memory size is channel-balanced
our approach should extend to power-of-two channel counts                                                 (same size), and 3.) the numbers of ranks and banks are
(e.g., 4,8) without changing the underlying model. In contrast,                                           channel-balanced (same topology). Next, we will cover bank
an effective 3- or 6-way channel interleaving would require                                               addressing of setups that do not satisfy all three requirements.
distinguishing a non-power-of-two channel selector, which our                                             Mixed Topology. First, we consider the case where require-
current tooling does not infer.                                                                           ments 1) and 2) are still satisfied, but the combined number of
   We recover function sets and selection conditions for each                                             ranks and banks differs between the two channels. We evaluate
available setup on a subset of our test systems (see Table II):                                           two scenarios: a single-rank (channel A) and dual-rank DIMM
Intel Core i9-9900K (S02), AMD Threadripper 1920X (S11),                                                  (channel B) of the same size, and 16 GB single-rank DIMM
Intel Xeon E5-1630 v4 (S07), Intel Core i5-7200U (S01),                                                   with 32 banks in channel A with two 8 GB DIMMs with
and AMD Ryzen 9 9950X (S13). Table III lists the different                                                16 banks each in channel B. 6 Since we have a same-size
categories of non-PTID configurations tested. The number                                                  setup, it is still possible to fully interleave the two channels.
of possible non-PTID evaluation setups is limited by what                                                 However, the indexing of ranks, bank groups, banks, and rows
each system supports, by the available DIMMs with the                                                     necessarily differs between the two channels.
correct number of ranks and banks, size, and ECC support,                                                    In the first scenario, channel B requires an additional rank-
and by the mapping classes that our current tooling can                                                   addressing function, while channel A needs to increment the
model. Consequently, it is not possible to test every possible                                            row index at a higher rate. Hence, both channels require
configuration type on every setup. Despite this, we have a large                                          their individual addressing function sets. Functions that are
enough range of systems available to test multiple systems                                                shared between the sets are globally valid. This must include
per configuration type. All recovered function sets pass the                                              a common channel selection function that determines which
consistency check outlined in Section V: they demonstrate the                                             set of addressing functions is applied to map a physical address
near-100 % conflict rate for the full conditional function set                                            to a DRAM bank. Table V shows the reverse-engineered
and half the conflict rate for each removed function.                                                     functions for a mixed-topology setup on five test systems. In
Linear Non-PTID Setups. Interleaving different DIMMs                                                      all three instances of the first scenario, channel A contains
and ranks is more performant than sequential addressing.                                                  5 functions and channel B contains an additional addressing
In a same-size non-PTID setup, it is still possible to fully                                              function to index the additional rank. The channel function
interleave the different types of DIMMs. We found that under                                              is part of each addressing function set. Most other functions
specific circumstances, these same-size non-PTID setups can                                               differ between the two sets because of shifted bits due to the
still exhibit globally valid bank addressing functions. Table IV                                          presence or absence of the additional rank selection function.
shows the recovered addressing functions on Intel Core i9-                                                For example, on the Intel Core i9-9900K the higher bits
9900K and AMD Threadripper 1920X with two single-rank                                                     18 ⊕ 22 are used in an additional function in channel B. In the
DIMMs of size 8 GB in channel A and a dual-rank DIMM                                                      remaining channel B functions, all function bits higher than or
of size 16 GB in channel B. The same function that is used                                                equal to 18 are shifted by 1 bit, e.g., from 0x48000 in channel
for rank selection in channel B is utilized to select which                                                 6 Unless explicitely stated otherwise DIMMs are assumed to have the same
DIMM is addressed in channel A. From an addressing function                                               number of banks per rank.




                                                                                                     10
                                                                   TABLE VI
      A DDRESSING FUNCTIONS FOR MIXED - SIZE SAME - TOPOLOGY NON -PTID SETUPS WITH 2 CONDITIONAL FUNCTION SETS ON I NTEL C ORE I 9-9900K
                                 (S02), AMD T HREADRIPPER 1920X (S11), AND I NTEL X EON E5-1630 V 4 (S07)
                                              Setup                      Cutoff                                                                                                        Set

                                                                        <16 GB                            0x4080, 0x4b300, 0x88000, 0x110000, 0x220000, 0x440000
                          S02
                                 1x2R(8 GB) + 1x2R(16 GB)
                                                                        >16 GB                                           0x2040, 0x44000, 0x88000, 0x110000, 0x220000
                                                                        <16 GB        0x100, 0x7FEC0, 0x44448000, 0x88890000, 0x111120000, 0x222207EC0
                          S11

                                 1x2R(8 GB) + 1x2R(16 GB)
                                                                        >16 GB                   0x3FFC0, 0x22204000, 0x44448000, 0x88890000, 0x1111003FC0
                                                                        <16 GB                  0x4000, 0x400040, 0x880000, 0x1100000, 0x2200000, 0x40510C0
                          S07




                                 1x2R(8 GB) + 1x2R(16 GB)
                                                                        >16 GB                                      0x2000, 0x200040, 0x440000, 0x880000, 0x1100000

                                                              TABLE VII
 A DDRESSING FUNCTIONS FOR MIXED - SIZE MIXED - TOPOLOGY NON -PTID SETUPS WITH 3 CONDITIONAL FUNCTION SETS ON I NTEL C ORE I 9-9900K
 (S02), AMD T HREADRIPPER 1920X (S11), I NTEL X EON E5-1630 V 4 (S07), I NTEL C ORE I 5-7200U (S01), I NTEL C ORE U LTRA 7 265K (S06) AND
                                                      AMD RYZEN 9 9950X (S13)
                Setup              Cutoff    Channel                              Set 1 [Channel = 0]                                                            Set 2 [Channel = 1]
                                  <16 GB     0xc3300                     0x4080, 0x48000, 0x90000, 0x120000                                        0x4080, 0x88000, 0x110000, 0x220000, 0x440000
       1x1R(8 GB) + 1x2R(16 GB)
                                  >16 GB                                                                       0x2040, 0x44000, 0x88000, 0x110000, 0x220000
S02




                                  <16 GB     0xc3300                     0x4080, 0x48000, 0x90000, 0x120000                                        0x4080, 0x88000, 0x110000, 0x220000, 0x440000
             3x1R(8 GB)
                                  >16 GB                                                                       0x2040, 0x44000, 0x88000, 0x110000, 0x220000
                                  <16 GB     0x100               0x44450000, 0x888A0000, 0x111107EC0, 0x222228000                           0x7FEC0, 0x44448000, 0x88890000, 0x111120000, 0x222207EC0
       1x1R(8 GB) + 1x2R(16 GB)
                                  >16 GB                                                                0x3FFC0, 0x22204000, 0x44448000, 0x88890000, 0x1111003FC0
S11




                                  <16 GB     0x100               0x44450000, 0x888A0000, 0x111107EC0, 0x222228000                           0x7FEC0, 0x44448000, 0x88890000, 0x111120000, 0x222207EC0
             3x1R(8 GB)
                                  >16 GB                                                                0x3FFC0, 0x22204000, 0x44448000, 0x88890000, 0x1111003FC0
                                  <16 GB    0x5555080                  0x200040, 0x440000, 0x880000, 0x1100000                                   0x4000, 0x400040, 0x880000, 0x2200000, 0x1100000
S07




       1x1R(8 GB) + 1x2R(16 GB)
                                  >16 GB                                                                      0x2000, 0x200040, 0x440000, 0x880000, 0x1100000
                                  <16 GB     0xc3300                     0x4080, 0x48000, 0x90000, 0x120000                                        0x4080, 0x88000, 0x110000, 0x220000, 0x440000
S01




       1x1R(8 GB) + 1x2R(16 GB)
                                  >16 GB                                                                       0x2040, 0x44000, 0x88000, 0x110000, 0x220000
       1x1R(8 GB) + 1x1R(16 GB)   <16 GB    0x49900                   0x4400, 0x8000, 0x22600, 0x50000, 0xa0000                                 0x4400, 0x8000, 0x10000, 0x22600, 0xa0000, 0x140000
S06




         (16 banks + 32 banks)    >16 GB                                                                     0x2100, 0x4000, 0x8000, 0x20700, 0x50000, 0xa0000
       1x1R(8 GB) + 1x1R(16 GB)   <16 GB     0x100            0x1E40, 0x44440800, 0x88881000, 0x111100200, 0x222200400                 0x3E40, 0x21080800, 0x42101000, 0x84200200, 0x108400400, 0x210802000
         (16 banks + 32 banks)    >16 GB                                                          0x1F40, 0x10840400, 0x21080800, 0x42100100, 0x84200200, 0x108401000
S13




                                  <32 GB     0x100      0x3E40, 0x42101000, 0x84200200, 0x108400400, 0x210802000, 0x421080800     0x3E40, 0x80000, 0x42100800, 0x84201000, 0x108400200, 0x210800400, 0x421002000
      1x1R(16 GB) + 1x2R(32 GB)
                                  >32 GB                                                     0x1F40, 0x40000, 0x21080400, 0x42100800, 0x84200100, 0x108400200, 0x210801000




A to 0x88000 in channel B. While the functions share many                                                    Mixed Size. Next, we consider the case where requirements
structural similarities, the only shared global function besides                                             1) and 3) are still satisfied, but channel A contains a larger
the channel function involves only bits below bit 18. Based                                                  amount of memory than channel B. While full channel inter-
on the observation of equivalent addressing of two single-rank                                               leaving is not possible, contiguous memory 2× the size of
DIMMs and a double-sized dual-rank DIMM, we hypothesize                                                      the memory in channel B is still operated in fully interleaved
that a 16 GB single-rank DIMM in channel A and two 8 GB                                                      channel mode [38]. In this setup, the first part of channel A
single-rank DIMMs in channel B can be addressed in the                                                       is fully interleaved with channel B, behaving identically to a
same fashion. The channel B function set should contain an                                                   PTID setup with a set of linear addressing functions, including
additional function to switch between the fully interleaved                                                  a channel function. The remaining upper portion of channel A
DIMMs. However, we did not have any larger single-rank                                                       is operated in single-channel mode. If this remaining region
DIMMs at the time of writing to confirm this hypothesis.                                                     is power-of-two-sized, it can also be addressed via a set
                                                                                                             of linear addressing functions without a channel function.
                                                                                                             Instead of the channel fuction in the mixed-topology case, in
   In the second scenario, each channel contains the same                                                    this scenario, the cutoff between the two contiguous memory
combined number of banks and therefore requires the same                                                     regions determines which addressing function set applies to a
total number of functions. Still, we find in our two test                                                    physical address.
setups (see Table V) that each channel is addressed with a
separate function set. In the previous section, we observed
that two single-rank DIMMs were addressed with the same                                                         We restrict our analysis to cases where the upper region is
addressing function as a double-sized dual-rank DIMM. This                                                   also a power-of-two, i.e., to setups where channel A contains
equivalence does not hold between single-rank DIMMs and                                                      twice as much memory as channel B. Table VI details the
double-sized single-rank DIMMs with double the number of                                                     recovered function sets for mixed-sized setups with an 8 GB
banks. Even when the total number of banks is the same across                                                dual-rank DIMM in Channel A and a 16 GB dual-rank DIMM
both channels, we observe distinct bank addresses when the                                                   in channel B on three test system. In each case, the lower
combined number of ranks differs between the channels.                                                       16 GB are fully interleaved via an additional channel function,



                                                                                                        11
                                                            TABLE VIII
                             BANK A DDDRESSING F UNCTIONS F OR EACH EVALUATED PTID SETUP ( SEE TABLE II)
               System                                                                                             Functions
                S02                                                             0x4080, 0x1b300, 0x48000, 0x90000, 0x120000
                S03                                                             0x4080, 0x1b300, 0x48000, 0x90000, 0x120000
                S04             0x82600, 0x102100, 0x104200, 0x820000, 0x111040000, 0x222080000, 0x444208000, 0x888410000
                S05                       0x49900, 0x82600, 0x42140000, 0x84204400, 0x108408000, 0x210810000, 0x4210a0000
                S06                       0x49900, 0x82600, 0x42140000, 0x84204400, 0x108408000, 0x210810000, 0x4210a0000
                S07                                            0x4000, 0x400040, 0x880000, 0x1100000, 0x2200000, 0x40510c0
                S08               0x40, 0x404100, 0x2020900, 0x20000080, 0x40000200, 0x80001000, 0x100002000, 0x200000400
                S09     0x40, 0x404100, 0x808200, 0x2020900, 0x40000080, 0x80000400, 0x100002000, 0x200004000, 0x400001000
                S10       0x80, 0x404100, 0x808200, 0x1010400, 0x2020800, 0x40000040, 0x80001000, 0x100004000, 0x400002000
                S11                                               0x100, 0x44450000, 0x888a0000, 0x111107ec0, 0x222208000
                S12                         0x100, 0x7e000, 0x42140000, 0x84204000, 0x108408000, 0x210810000, 0x4210a0000
                S13                                  0x1f40, 0x21080800, 0x42100100, 0x84200200, 0x108401000, 0x210840400
                S14                                              0x3ffc0, 0x44448000, 0x88890000, 0x111103fc0, 0x222204000
                S15                     0x3e40, 0x40214100, 0x42101000, 0x84200200, 0x108400400, 0x210802000, 0x421080800
                S16                                    0x40, 0x21080800, 0x42100100, 0x84200200, 0x108401000, 0x210840400



resulting in function sets with 6 elements. The remaining upper         the channel function for various setups on this machine: While
region is indexed single-channel via 5 addressing functions.            all setups have 8,9,12,13 as channel bits, some have bits 15 and
Mixed Topology and Mixed Size. Finally, we consider                     18 in addtion, while others have bits 18 and 19 instead. We also
the combined case that only satisfies 1), but mixes different           found that the absence of pure row bits in PTID setups does
numbers of ranks and banks and sizes. We evaluate three                 not imply the absence of pure row bits on the same machine
different scenarios: 3 identical DIMMs, a power-of-two num-             in a non-PTID setup. In PTID setups, Intel Core Ultra 7 265K
ber of DIMMs of different size and rank, and a power-of-                (S06) utilizes all addressing bits in bank functions, while the
two number of DIMMs of different size and same rank,                    mixed-size and mixed-topology setup exhibits pure row bits
but differing number of banks. These setups combine the                 again. On the other test systems, the presence of pure row
characteristics of the two cases discussed above. Again, we             bits in the tested non-PTID setups matches the PTID findings
restrict the size difference to a power of two. We observe a            in prior work: the AMD machines (S11, S13) demonstrates
cutoff between two contiguous memory regions, with the lower            no pure row bits, while the older Intel Core (S01, S02) and
region operating in dual-channel mode and the upper region in           Xeon (S07) machines do.
single-channel mode. Below the cutoff, we observe different
bank addressing function sets for each channel. Hence, we                           VII. E VALUATION OF PTID S ETUPS
obtain three addressing function sets: above the cutoff, below             We compare our tool against 7 state-of-the-art tools on 15
the cutoff in channel B, and below the cutoff in channel A.             systems (S02–S16) across a wide range of DIMM setups,
Assuming channel A contains the 2 DIMMs, the larger dual-               as shown in Table II. To demonstrate the effectiveness of
rank DIMM, or the DIMM with more banks, in each scenario,               DREAMS on PTID setups, we compare it with existing
respectively, each of these function sets contains 1 more               tools [4, 7, 9, 15, 16, 18, 19]. As we focus on generic
function than the previous one: an additional channel function          reverse engineering, we exclude tools that are platform-specific
below the cutoff to address the channel and an additional rank          (RISC-V [17]), require manually determined parameters (Su-
or DIMM or bank selection function in channel A. Table VII              doku [20]) or rely on system features not widely available.
shows the recovered function sets for all three configurations,         We decided to exclude the tool by Helm et al. [8] since the
with either 3 identical DIMMs or 2 DIMMs of different sizes             required performance counters are only available on a single
and topologies, across 6 test systems.                                  one of our 16 test systems. Further, Xiao et al. [6] do not
   Overall, we observe that the function sets for different             provide a public artifact and their approach has already been
setups on the same machine have similarities, but we still do           demonstrated to be non-generic by Wang et al. [7]. We evaluate
not have a consistent and predictable form of transforming              the performance, correctness, and reliability of recovering lin-
functions from one setup to another. For example, for Intel             ear functions on setups with power-of-two number of DIMMs
Core i9-9900K (S02), we observe precise function set matches            of identical size and number of ranks and banks.
for channel A containing a single-rank 8 GB DIMM, indpen-               Methodology. To determine not only correctness, but also
dently from whether channel B containes an 8 GB or 16 GB                reliability and consistency, we execute each function recovery
dual-rank DIMM. Still, we observe different bits appearing in           tool 10 times on each test system and record the runtime and



                                                                   12
                         TABLE IX
                                                                                                                                            100%
   AVERAGED RUNTIME , CORRECTNESS , AND STABILITY OF TESTED                                         DRAMA
   ADDRESS REVERSING TOOLS OVER 10 RUNS ON 15 TEST SYSTEMS .                                      DRAMDig                                   50%
                                                                                                    AMDRE                                   25%
                                                                                                  Frigo et al.
        Tool                Runtime[s] ↓ Correctness[%] ↑ Stability[bits] ↓                           DARE                                  12.5%
                                                                                                Knock-Knock                                 6.25%
        DRAMA                    1895.7               11.2             23.3                       Chen et al.                               3.13%
                                                                                              DREAMS (ours)
        DRAMDig                    169.7               3.3              0.1




                                                                                                                 S02
                                                                                                                 S03
                                                                                                                 S04
                                                                                                                 S05
                                                                                                                 S06
                                                                                                                 S07
                                                                                                                 S08
                                                                                                                 S09
                                                                                                                 S10
                                                                                                                 S11
                                                                                                                 S12
                                                                                                                 S13
                                                                                                                 S14
                                                                                                                 S15
                                                                                                                 S16
        AMDRE                    1295.9                8.0              1.5
        Frigo et al. [15]        2215.3               14.8              0.4
        DARE                       418.4              23.2              5.4        Fig. 6. Highest achieved function correctness percentage across 10 runs for
                                                                                   each DRAM function recovery tool on our 15 test systems. Each missing or
        Knock-Knock                 17.5               1.8              0.0
                                                                                   incorrect function halves the percentage.
        Chen et al. [19]            26.8               4.2              8.1

        DREAMS (ours)               22.1              100               0.0

                                                                                   systems. DRAMA produces the least stable output with 23.3
                                                                                   bits variability, followed by the tool by Chen et al. [19] with
recovered functions of each run. We calculate the arithmetic                       8.1 bits. The most stable existing tool is DRAMDig, with a
mean of the runtime on each system and compute the geomet-                         stability of 0.1 bits, which is comparable to our tool’s stability
ric mean across the 15 test systems. To evaluate correctness,                      of 0.0 bits.
we compare each function set with reference functions verified                     Possible Failure Reasons. Some of our results are to be
using the methodology of Heckel et al. [37] for each system,                       expected given the assumptions and inner workings of the
listed in Table VIII. First, we generate 2 500 random physical                     tested tools. All tested tools besides Knock-Knock [18] and
address pairs. For each pair, both addresses map to the same                       Chen et al. [19] use brute-force methods to identify linear
bank according to the reference functions. Next, we determine                      addressing functions. Depending on the complexity, e.g., the
the fraction of these address pairs that map to each bank. The                     number of bits used in these functions, this process can result
sample size guarantees a standard error ≤ 0.01%. Finally, we                       in a long runtime. In contrast, DREAMS performs targeted
take the maximum percentage of correctly grouped addresses                         measurements and bit flips to recover the addressing functions,
across the 10 runs per system and compute the arithmetic                           thereby achieving significantly greater efficiency.
mean across all test systems. Note that the term correctness                          Several tools face restrictions in what type of functions
here does not constitute a comparison against physical ground                      they can principally recover. Frigo et al. [15] state that
truth. We consider a set of functions to be correct, if they can                   their tools make significant assumptions regarding the bits
fully explain all observed row-conflict behavior. To evaluate                      used for different purposes, limiting its scope mostly to the
the stability of the function recovery, we measure the pairwise                    Intel consumer platforms they tested [39]. AMDRE recovers
Hamming distance between the recovered function sets for                           functions inside a 2 MB allocated huge page. Hence, it cannot
each run; e.g., a distance of 0 bits indicates that all sets are                   recover bank bits above and including bit 21 used by newer
equal. We add the distances for a single run, then compute                         Intel Core and AMD systems. Jattke et al. [9] were the first
the arithmetic mean across all runs on the same system, and                        to shift physical addresses by a PCI reclaim offset before
finally compute the arithmetic mean across these per-system                        applying linear XOR functions. Since no tools besides DARE
results. The results over all systems are shown in Table IX.                       and DREAMS account for these offsets, they failed on many
Figure 6 provides a visual overview of which tools yielded                         of our AMD-based test systems. Only DREAMS handles
correct results on which systems. For each combination of tool                     PCI reclaims correctly on Intel server CPUs. DRAMDig [7]
and system, we consider the maximum correctness achieved                           implicitely assumes the presence of pure row bits, which is
across 10 runs of the tool on the system.                                          not the case on many newer Intel consumer generations and
Results. For Knock-Knock [18], reverse-engineering failed                          AMD devices resulting in recovery failure. The tool introduced
on all of our tested systems; i.e., the tool did not return any                    by Chen et al. [19] failed to recover complete functions on
functions. We indicate the function as 0x00 when the tested                        some systems because it cannot handle bits used by multiple
tool returned no function. In our experiments, Knock-Knock                         functions. We found that 13 out of the 15 tested systems PTID
reaches a stability of 0.0, a runtime of 17.5 s, and a correctness                 setups had at least one bit that was shared across multiple
of 1.8 %. Since Knock-Knock did not return any functions, we                       functions. DREAMS correctly handles function overlap via a
exclude Knock-Knock in the following discussion.                                   SAT-solver-based approach on all of our test systems. Many
   The tool by Frigo et al. [15] runs on average the longest,                      of these restrictions of prior work either lead to complete
followed by DRAMA [4] and AMDRE [16]. With 22.1 s                                  function recovery failure or result in partial functions. For
on average, DREAMS is the fastest, closely followed by                             example, on S02 (the system where most tools succeeded)
Chen et al. [19] with 26.8 s on average. Among the existing                        the tool by Chen et al. [19] only achieves partial function
tools, DARE [9] achieves the highest average best-run correct-                     recovery, precisely not detecting overlapping function (parts)
ness of 23.2 % recovering fully correct functions in 3 tested                      while recovering all functions that did not overlap at all. When
setups, followed by the tool by Frigo et al. [15] with 14.8 %. In                  picking colliding addresses based on a set of bank addressing
contrast, DREAMS produces stable and correct results on all                        functions, e.g., for a Rowhammer attack, each correct function



                                                                              13
                                                                                                                                             TABLE X
                                    Bit error probability   True capacity                                            C OMPARISON WITH DRAM AND MEMORY- SYSTEM COVERT CHANNELS .
                                                                                                                     Work                   Mechanism                              Reported Capacity
                         1




                                                                                        True Capacity [Kbps]
Bit error probability


                                                                                  400                                Wu et al. [40]         Memory-bus lock contention             739 bit/s
                        0.8
                                                                                                                     Pessl et al. [4]       DRAM row-buffer conflicts              2.1 Mbit/s
                        0.6                                                                                          Lv et al. [41]         DRAM row-buffer conflicts              12 kbit/s
                        0.4                                                       200                                Paiva et al. [42]      DRAM power via RAPL telemetry          936 bit/s
                                                                                                                     Dagli et al. [43]      Shared-DRAM contention                 5.9 kbit/s
                        0.2
                                                                                                                     Bostanci et al. [32]   Rowhammer-defense latency (PRAC/RFM)   39.0 kbit/s/48.7 kbit/s
                         0                                                        0                                  DREAMS                 DRAM row-buffer conflicts              299 ± 36 kbit/s
                         10−5 10−4 10−3 10−2 10−1 100             101       102
                                      Raw capacity [Mbps]

Fig. 7. Covert-channel performance over 20 runs with one same-bank sender                                           zero bit, the sender stays idle. The receiver repeatedly accesses
address and one receiver address. The x-axis shows the mean raw capacity of                                         and times its own address: an active sender frequently opens
each bit-slot group. Shaded areas show the standard error.                                                          the sender row, causing receiver row conflicts, while an idle
                                                                                                                    sender lets the receiver row remain open more often, causing
                                                                                                                    faster row-buffer hits. The receiver decodes the bit by voting
doubles the likelihood of bank collision. In contrast, a partial
                                                                                                                    over the timing samples collected during the bit slot.
addressing function, even if it just misses a single bit, does
                                                                                                                       Figure 7 shows the aggregated result over 20 runs per bit-
not double the likelihood of a bank collision.
                                                                                                                    slot length, with each point placed at the mean raw capacity of
   We only provide a manually determined threshold to tools
                                                                                                                    that bit-slot group. The channel reaches its highest true capac-
that do not implement this functionality themselves or pro-
                                                                                                                    ity7 of 299 ± 36 kbit/s at a raw bitrate of 732 kbit/s, with a bit
duced very unstable thresholds across several runs, such as
                                                                                                                    error probability of 16.4 %. For a more conservative operating
Knock-Knock and TRRespass. For tools that automatically
                                                                                                                    point, 45.8 kbit/s raw bitrate still yields 41.9 ± 2.0 kbit/s true
determine thresholds, a failure to determine a correct threshold
                                                                                                                    capacity with a mean bit error probability of 2.08 ± 1.60 %.
can also lead to incorrectly recovered functions. Finally, some
tools, such as DRAMA, might fail due to system noise as their                                                          Our covert channel is in the order of magnitude of prior
recovery approaches may not be sufficiently noise-resilient.                                                        DRAM-based covert channels [44], as shown in Table X.
                                                                                                                    We conclude that non-PTID setups do not prevent DRAM
                                 VIII. S ECURITY E VALUATION                                                        covert channels: once the addressing functions are recov-
   Reverse-engineered DRAM addressing functions have di-                                                            ered correctly, the same row-buffer primitive becomes usable
rect security implications beyond recovering an undocu-                                                             on configurations where previous reverse-engineering tools
mented hardware configuration. They make DRAM-internal                                                              would misclassify address pairs or fail entirely. Consequently,
contention predictable from software and allow an attacker                                                          DRAM-bank partitioning, memory coloring, VM placement,
to deliberately select addresses that share, for instance, a                                                        and similar isolation mechanisms need to and, with our work,
bank but not a row, or a bank and a row. We evaluate this                                                           can account for non-PTID mapping behavior rather than
impact with two components. Both components are evaluated                                                           assuming one global bank-function set.
on S13, an AMD Ryzen 9 9950X (Zen 5) system with one
8 GB (16 banks) and one 16 GB (32 banks) single-rank DDR5                                                           B. Rowhammer Hammering Budget
DIMM. First, we use a row-buffer covert channel, as this is                                                            Correct DRAM functions are equally relevant for Rowham-
the most direct primitive enabled by correct bank addressing                                                        mer attacks, where the attacker must spend a limited refresh
functions and a useful indicator for other attacks relying on the                                                   interval on useful aggressor accesses [3, 9, 10, 15, 26, 45, 46].
same row-hit and row-conflict behavior [4]. Second, we model                                                        For example, on our S13 system, one flush-based hammering
how wrong or incomplete functions reduce the Rowhammer                                                              round with the selected address pattern takes 774 cycles, so
budget within one refresh interval, because compensating for                                                        a 64 ms refresh interval at 3 GHz allows at most 248 062
uncertain bank-conflict predictions requires hammering more                                                         rounds. This budget only fully contributes to Rowhammer if
candidate addresses.                                                                                                the selected address group is a real bank conflict. If only a
                                                                                                                    fraction p of predicted conflicts is correct, the useful work
A. Covert Channel
                                                                                                                    drops proportionally: 50 % correct predictions leave about
   The covert channel follows the DRAMA row-buffer covert                                                           124 000 useful rounds, 25 % leave about 62 000, and 10 %
channel [4]. Sender and receiver each use one private address;                                                      leave about 25 000. Compensating with more candidates fur-
the channel does not require shared memory, but it requires                                                         ther dilutes the refresh window, as splitting it over n groups
suitable same-bank addresses. With incorrect or only globally                                                       leaves only 248 062/n rounds per group and wrong groups
valid addressing functions, same-bank selection becomes un-                                                         consume time without producing useful activations. This is
reliable on non-PTID setups, while DREAMS can choose such
address pairs for any region. To transmit a one bit, the sender                                                       7 True capacity from Shannon’s theorem: T = C · (1 + ((1 − p) · log (1 −
                                                                                                                                                                                           2
repeatedly accesses its address during the bit slot. To transmit a                                                  p) + p · log2 (p))), with p the bit error probability and C the raw capacity.




                                                                                                               14
still optimistic, since memory-controller scheduling and re-              Knock [18], which uses null-space analysis to reduce the
quest merging, bank-level parallelism, cache and TLB effects,             search space and supports overlapping linear functions in the
TRR sampling behavior, temporal variation in disturbance                  PTID model. In our evaluation, however, Knock-Knock did
thresholds, and self-interference inside the hammering loop               not recover a correct function set on any tested system. This
are not accounted for [15, 45, 47, 48]. The completeness                  may be improved with engineering changes, such as better
of reverse engineering can therefore decide whether enough                threshold selection, offset handling, or address selection, i.e.,
useful activations fit into one refresh window and Rowhammer              steps that help with automation of the reverse-engineering.
is feasible or not, i.e., in line with Heckel et al. [5].                 While Knock-Knock then may succeed on additional PTID
                                                                          systems, these adaptations would not address the central
            IX. D ISCUSSION AND L IMITATIONS                              non-PTID challenge: mixed-size and mixed-topology setups
   Reverse-engineered DRAM functions have both offensive                  require conditional function sets that are valid only for selected
and defensive applications. The most well-known applica-                  address ranges or channels, whereas prior tools still assume
tion is in Rowhammer attacks [3, 4, 9, 10, 49], where the                 one globally valid set of linear functions.
knowledge of the DRAM addressing functions allows an                         Since hardware vendors do not publish bank addressing
attacker to efficiently target specific banks and even rows               functions, verification against ground truth is not possible. The
in memory. While hammering in principle is also possible                  verification procedure outlined in Section V ultimately relies
without knowledge of the addressing functions, using single-              on the same row-conflict timing side channel as our function
sided, one-location, or RowPress-style hammering [2, 50–52],              recovery. Therefore, it suffers from the same restriction as
the more effective double-sided and many-sided hammering                  prior work et al. [37]: it provides a meaningful consistency
techniques require precise knowledge [2, 15, 26, 45, 46, 53].             check, but does not constitute independent proof of correct-
Heckel et al. [5] demonstrated in a large-scale Rowhammer                 ness. Prior work [4], however, demonstrated that row-conflict
study that the lack of correctly reverse-engineered DRAM                  timing measurements were consistent with physical probes.
addressing functions is a central limitation for the effectiveness        Furthermore, since the row-conflict timing side channel does
of Rowhammer attacks in practice. Prior work also utilized                not leak the ordering of banks, there are equivalent bank
DRAM row-buffer behavior for row-hit and row-conflict side                addressing functions that explain the same row-conflict obser-
channels [4, 54–56]. Some memory coloring and partitioning                vations. Therefore, our verification does not prove that these
schemes take DRAM banks and other linear indexing functions               exact functions are indeed implemented in hardware, rather it
into account and, therefore, require knowledge of the DRAM                demonstrates that the model is internally consistent, following
addressing functions [11–13, 57]. Software Rowhammer mit-                 the approach of software-only verification of prior work [37].
igations based on physical row or bank isolation can likewise                While our approach goes beyond the linearity assumption,
benefit from accurate DRAM address mappings [58–60].                      completeness is infeasible in the vast design space available to
   Our approach builds upon observations and mechanisms                   CPU manufacturers. For example, if a memory controller scat-
from prior DRAM function recovery work, but targets a differ-             tered DRAM addresses with a cryptographic function, reverse
ent failure mode. In contrast to brute-force based approaches             engineering would require inferring the cryptographic key,
such as DRAMA [4], we use an analytical approach following                which good cryptographic functions are designed to prevent.
the line of work of Xiao et al. [6] and Chen et al. [19].                 Even without cryptographic functions, some designs may be
In particular, identifying pure row bits, pure row pairs, and             outside the scope of our approach and prior approaches. Our
bank bit groups is conceptually similar to Chen et al. [19],              observations point to non-linear combinations of linear func-
but DREAMS uses these observations differently: we use                    tions over memory ranges, but some hardware may directly use
structured bit-difference measurements for threshold selection,           non-linear functions, similar to non-power-of-two last-level
construct a combined pure row mask, and then test single                  cache slices. Systems that directly interleave a non-power-
candidate bits together with this mask in the RA-SBDR test.               of-two number of effective channels, e.g., three or six, may
However, analytical approaches that reason about bits or bit              therefore require extensions that handle non-linear functions,
pairs locally can miss functions whose bits overlap with other            such as the cache-slice approach by Gerlach et al. [31].
functions. The approach of Xiao et al. has already been shown             Similarly, we do not claim to cover every possible asymmetric
to fail in such cases [7], and our evaluation shows that for              setup. Our evaluation covers a substantial set of non-PTID
the approach of Chen et al. this limitation still applies. For            configurations not addressed by prior work, while focusing
example, on S02, where we observed the highest success rate               on configurations supported by our test systems: power-of-
among prior tools, the approach of Chen et al. recovered only             two effective channel counts, identical DIMMs within each
the non-overlapping parts of the channel function and missed              channel, and equal-sized or 2×-sized channel regions. Other
the two functions that share bits with this channel function.             asymmetric cases remain open, including non-power-of-two
DREAMS addresses this limitation with a SAT-based recovery                numbers of effectively interleaved channels, non-power-of-two
step that models the interaction between multiple candidate               size ratios between channels, and channels populated with
bits simultaneously, preserving the performance advantages of             different DIMMs internally. For non-power-of-two size ratios,
an analytical approach while recovering overlapping functions             the controller may follow the same pattern as the power-of-two
reliably. The closest prior work in terms of runtime is Knock-            cases, but additionally splitting the upper single-channel space



                                                                     15
into multiple contiguous regions. For internally asymmetric             Publishing our methodology, while witholding functions or
channels, the mapping may likewise remain simple, e.g.,                 tooling, would not prevent malicious actors from reimplement-
placing DIMMs linearly within a channel, but this requires              ing our algorithm. However, it hinders other reseachers to gain
additional conditions that our current model does not infer.            a wider understanding of these mapping behaviors, reverse-
Non-power-of-two interleaved channel counts are potentially             engineer the functions on their own systems, build on our
more demanding, as they may require a genuinely non-linear              methodology, e.g., extending it to further asymmetric setups,
selector similar to non-power-of-two last-level cache slices and        and ultimately develop informed mitigations. Consistent with
could benefit from techniques such as Gerlach et al. [31].              established norms in the security literature, we judge the
Future work should extend the tooling to these cases and                defensive and scientific value of full disclosure to outweigh the
determine whether they continue the observed pattern, i.e.,             risk, and release both the tool and the discovered addressing
conditional selection among locally linear function sets, or            functions publicly.
require a more general non-linear model. Still, our work is
the first to address non-PTID setups with a novel approach                                XII. ACKNOWLEDGMENT
that accounts for conditional function sets, and we are able               We thank Mikka Rainer and Michael Schwarz for dis-
to successfully reverse-engineer functions on a wide range              cussions, early confirmation experiments and hardware ac-
of systems with different non-PTID setups, demonstrating the            cess. This research is supported in part by the Euro-
practical applicability of our approach.                                pean Research Council (ERC project FSSec 101076409),
                                                                        the Austrian Science Fund (FWF SFB project SPyCoDe
                      X. C ONCLUSION                                    10.55776/F85, FWF projects NeRAM 10.55776/I6054 and
   Rowhammer-style security evaluations, DRAM side chan-                RAMSys 10.55776/PIN1109425), the Deutsche Forschungs-
nels, and DRAM isolation mechanisms rely on correct knowl-              gemeinschaft (grant no. 503876675), and the European Union
edge of which physical addresses share a DRAM bank. After               (grant no. ROF-SG20-3066-3-2-2). Additional funding was
a decade of research reverse-engineering these mappings,                provided by generous gifts from Intel. Any opinions, findings,
we discovered that non-PTID setups can follow previously                and conclusions or recommendations expressed in this paper
unknown conditional DRAM mappings, where different parts                are those of the authors and do not necessarily reflect the
of memory obey different locally valid linear function sets.            views of the funding parties. We utilized the following LLM
DREAMS is the first approach to reliably recover DRAM                   tools: Claude and ChatGPT. These tools were used for wording
bank addressing functions for these setups by detecting bit-            improvements, improvements of selected sentences for clarity
inconsistent behavior, recovering the applicable function sets          and presentation, and assistance with figure presentation. All
and their selection conditions, and verifying the resulting             LLM-assisted output was reviewed, edited, and verified by the
conditional mapping in software.                                        authors.
   DREAMS also handles overlapping functions by using
SAT constraints to model interactions between candidate bits,                                    R EFERENCES
allowing one recovery pipeline to cover both PTID and non-               [1] Y. Kim, R. Daly, J. Kim, C. Fallin, J. H. Lee, D. Lee,
PTID setups. We evaluate DREAMS on 19 non-PTID DIMM                          C. Wilkerson, K. Lai, and O. Mutlu, “Flipping Bits
configurations across 6 Intel and AMD DDR4/DDR5 systems,                     in Memory Without Accessing Them: An Experimental
recovering mappings with up to 3 conditional function sets                   Study of DRAM Disturbance Errors,” in ISCA, 2014.
selected by address cutoffs and channel functions.                       [2] M. Seaborn, “Exploiting the DRAM rowhammer
                                                                             bug to gain kernel privileges,” 2015. [Online].
              XI. E THICAL C ONSIDERATIONS                                   Available: http://googleprojectzero.blogspot.com/2015/
   All experiments were solely performed on machines owned                   03/exploiting-dram-rowhammer-bug-to-gain.html
and controlled by our lab that did not contain any confi-                [3] D. Gruss, C. Maurice, and S. Mangard, “Rowhammer.js:
dential or sensitive data. DREAMS is dual-use, as are most                   A Remote Software-Induced Fault Attack in JavaScript,”
offensive-security artifacts (e.g., DRAMA [4], TRRespass[15],                in DIMVA, 2016.
Phoenix[10]): the recovered addressing functions could im-               [4] P. Pessl, D. Gruss, C. Maurice, M. Schwarz, and
prove Rowhammer, covert-channels, or isolation bypass at-                    S. Mangard, “DRAMA: Exploiting DRAM Addressing
tacks, but they are equally necessary for developing and evalu-              for Cross-CPU Attacks,” in USENIX Security, 2016.
ating sound defenses. Prior bank function reverse engineering            [5] M. Heckel, N. Sayadi, J. Juffinger, C. Fiedler, D. Gruss,
works [4, 7, 18, 19] have published functions for common                     and F. Adamsky, “FlippyRAM: A Large-Scale Study of
architectures, as well as released full artifacts. Hence, for                Rowhammer Prevalence,” in NDSS, 2026.
many setups, bank addressing functions are already known                 [6] Y. Xiao, X. Zhang, Y. Zhang, and R. Teodorescu, “One
or can be reverse-engineered with some manual effort, e.g.,                  Bit Flips, One Cloud Flops: Cross-VM Row Hammer
to make existing tools more noise-resistant. While our artifact              Attacks and Privilege Escalation,” in USENIX Security,
extends the capabilities of these tools to (a smaller number of)             2016.
non-PTID setups, it does not change the nature of the dual-              [7] M. Wang, Z. Zhang, Y. Cheng, and S. Nepal,
use risk consideration regarding bank addressing functions.                  “DRAMDig: A Knowledge-assisted Tool to Uncover



                                                                   16
     DRAM Address Mapping,” in Design Automation Con-                [22] JEDEC Solid State Technology Association, “DDR4
     ference (DAC), 2020.                                                 SDRAM Standard,” 2021. [Online]. Available: https:
 [8] C. Helm, S. Akiyama, and K. Taura, “Reliable Reverse                 //www.jedec.org/standards-documents/docs/jesd79-4a
     Engineering of Intel DRAM Addressing Using Perfor-              [23] ——, “DDR5 SDRAM Standard,” 2024. [Online].
     mance Counters,” in Modeling, Analysis, and Simulation               Available: https://www.jedec.org/standards-documents/
     of Computer and Telecommunication Systems (MAS-                      docs/jesd79-5c01
     COTS). IEEE, 2020.                                              [24] M. Seaborn and T. Dullien, “Exploiting the DRAM
 [9] P. Jattke, M. Wipfli, F. Solt, M. Marazzi, M. Bölcskei,             Rowhammer bug to gain kernel privileges,” in Black Hat
     and K. Razavi, “ZenHammer: Rowhammer Attacks on                      USA, 2015.
     AMD Zen-based Platforms,” in USENIX Security, 2024.             [25] F. de Ridder, P. Jattke, and K. Razavi, “Posthammer:
[10] D. Meyer, P. Jattke, M. Marazzi, S. Qazi, D. Moghimi,                Pervasive Browser-based Rowhammer Attacks with Post-
     and K. Razavi, “Phoenix: Rowhammer Attacks on DDR5                   poned Refresh Commands,” in USENIX Security, 2025.
     with Self-Correcting Synchronization,” in S&P, 2026.            [26] F. de Ridder, P. Frigo, E. Vannacci, H. Bos, C. Giuf-
[11] H. Yun, R. Mancuso, Z.-P. Wu, and R. Pellizzoni, “PAL-               frida, and K. Razavi, “SMASH: Synchronized Many-
     LOC: DRAM Bank-Aware Memory Allocator for Perfor-                    sided Rowhammer Attacks From JavaScript,” in USENIX
     mance Isolation on Multicore Platforms,” in Real-Time                Security, 2021.
     and Embedded Technology and Applications Symposium              [27] K. Sudan, N. Chatterjee, D. Nellans, M. Awasthi, R. Bal-
     (RTAS), 2014.                                                        asubramonian, and A. Davis, “Micro-Pages: Increasing
[12] N. Suzuki, H. Kim, D. de Niz, B. Andersson, L. Wrage,                DRAM Efficiency with Locality-Aware Data Placement,”
     M. Klein, and R. Rajkumar, “Coordinated Bank and                     in ASPLOS, 2010.
     Cache Coloring for Temporal Protection of Memory Ac-            [28] S. P. Muralidhara, L. Subramanian, O. Mutlu, M. Kan-
     cesses,” in International Conference on Computational                demir, and T. Moscibroda, “Reducing Memory Inter-
     Science and Engineering, 2013.                                       ference in Multi-Core Systems via Application-Aware
[13] T. Kloda, M. Solieri, R. Mancuso, N. Capodieci, P. Va-               Memory Channel Partitioning,” in MICRO, 2011.
     lente, and M. Bertogna, “Deterministic Memory Hierar-           [29] L. Kirk, “Tailslayer,” 2026. [Online]. Available: https:
     chy and Virtualization for Modern Multi-Core Embedded                //github.com/LaurieWired/tailslayer
     Systems,” in Real-Time and Embedded Technology and              [30] AMD, “BIOS and Kernel Developer’s Guide
     Applications Symposium (RTAS), 2019.                                 (BKDG) for AMD Family 16h Models 00h-0Fh
[14] M. Seaborn, “How physical addresses map to                           Processors,” 2015. [Online]. Available: https://www.
     rows and banks in DRAM,” 2015. [Online].                             amd.com/content/dam/amd/en/documents/archived-tech-
     Available: http://lackingrhoticity.blogspot.com/2015/05/             docs/programmer-references/48751 16h bkdg.pdf
     how-physical-addresses-map-to-rows-and-banks.html               [31] L. Gerlach, S. Schwarz, N. Faroß, and M. Schwarz,
[15] P. Frigo, E. Vannacci, H. Hassan, V. van der Veen,                   “Efficient and generic microarchitectural hash-function
     O. Mutlu, C. Giuffrida, H. Bos, and K. Razavi, “TRRes-               recovery,” in S&P, 2024.
     pass: Exploiting the Many Sides of Target Row Refresh,”         [32] F. N. Bostancı, O. Canpolat, A. Olgun, I. E. Yüksel,
     in S&P, 2020.                                                        K. Kanellopoulos, M. Sadrosadati, A. G. Yağlıkçı, and
[16] M. Heckel and F. Adamsky, “Reverse-Engineering Bank                  O. Mutlu, “Understanding and Mitigating Covert Chan-
     Addressing Functions on AMD CPUs,” in DRAMSec                        nel and Side Channel Vulnerabilities Introduced by Row-
     Workshop, 2023.                                                      Hammer Defenses,” in MICRO, 2025.
[17] M. Marazzi and K. Razavi, “RISC-H: Rowhammer At-                [33] L. Cojocar, K. Razavi, C. Giuffrida, and H. Bos, “Ex-
     tacks on RISC-V,” in DRAMSec Workshop, 2024.                         ploiting Correcting Codes: On the Effectiveness of ECC
[18] A. Plin, L. Casalino, T. Rokicki, and R. Salvador,                   Memory Against Rowhammer Attacks,” in S&P, 2019.
     “Knock-Knock: Black-Box, Platform-Agnostic DRAM                 [34] L. De Moura and N. Bjørner, “Z3: An efficient SMT
     Address-Mapping Reverse Engineering,” in uASC, 2025.                 solver,” in International conference on Tools and Al-
[19] W. Chen, S. Tang, Y. Tang, X. Luo, Y. Zhang, and                     gorithms for the Construction and Analysis of Systems.
     W. Qiang, “ρHammer: Reviving RowHammer Attacks on                    Springer, 2008, pp. 337–340.
     New Architectures via Prefetching,” in MICRO, 2025.             [35] M. Schwarz, “misc0110/PTEditor,” 2026. [Online].
[20] M. Wi, W. Doh, S. Baek, S. Park, M. Erez, and J. H. Ahn,             Available: https://github.com/misc0110/PTEditor
     “Sudoku: Refining DRAM Address Mapping through                  [36] Intel, “Intel 64 and IA-32 Architectures Software De-
     Advanced Timing and Configuration Analysis,” IEEE                    veloper’s Manual, Volume 3 (3A, 3B & 3C): System
     Access, 2026.                                                        Programming Guide,” 2024.
[21] I. Micron Technology, “DDR4 SDRAM: MT40A1G4,                    [37] M. Heckel, F. Adamsky, J. Juffinger, F. Rauscher, and
     MT40A512M8, MT40A256M16,” 2014. [Online].                            D. Gruss, “Verifying DRAM Addressing in Software,”
     Available: http://www.micron.com/∼/media/documents/                  in ESORICS, 2025.
     products/data-sheet/dram/ddr4/4gb ddr4 sdram.pdf                [38] Intel, “12th Generation Intel Core Processors: Datasheet
                                                                          Volume 1,” 2021.



                                                                17
[39] P. Frigo, E. Vannacci, H. Hassan, V. van der Veen,                 [54] V. van der Veen, Y. Fratantonio, M. Lindorfer, D. Gruss,
     O. Mutlu, C. Giuffrida, H. Bos, and K. Razavi, “TR-                     C. Maurice, G. Vigna, H. Bos, K. Razavi, and C. Giuf-
     Respass Github Repository,” 2020. [Online]. Available:                  frida, “Drammer: Deterministic Rowhammer Attacks on
     https://github.com/vusec/trrespass/tree/master/drama                    Mobile Platforms,” in CCS, 2016.
[40] Z. Wu, Z. Xu, and H. Wang, “Whispers in the Hyper-                 [55] W. Wang, G. Chen, X. Pan, Y. Zhang, X. Wang, V. Bind-
     space: High-bandwidth and Reliable Covert Channel                       schaedler, H. Tang, and C. A. Gunter, “Leaky Cauldron
     Attacks inside the Cloud,” ACM Transactions on Net-                     on the Dark Land: Understanding Memory Side-Channel
     working, 2014.                                                          Hazards in SGX,” in CCS, 2017.
[41] Z. Lv, Y. Zhao, C. Zhang, and H. Li, “DRAMD: De-                   [56] P. Frigo, C. Giuffrida, H. Bos, and K. Razavi, “Grand
     tect Advanced DRAM-Based Stealthy Communication                         Pwning Unit: Accelerating Microarchitectural Attacks
     Channels with Neural Networks,” in IEEE Conference                      with the GPU,” in S&P, 2018.
     on Computer Communications, 2020.                                  [57] J. Hofmann, C. Fournet, B. Köpf, and S. Volos, “Gaus-
[42] T. B. Paiva, J. Navaridas, and R. Terada, “Robust Covert                sian Elimination of Side-Channels: Linear Algebra for
     Channels Based on DRAM Power Consumption,” in                           Memory Coloring,” in CCS, 2024.
     International Conference on Information Security, 2019.            [58] F. Brasser, L. Davi, D. Gens, C. Liebchen, and A.-R.
[43] I. Dagli, J. Crea, S. Seckiner, Y. Xu, S. Köse, and M. E.              Sadeghi, “CAn’t Touch This: Software-only Mitigation
     Belviranli, “MC³: Memory Contention-Based Covert                        against Rowhammer Attacks targeting Kernel Memory,”
     Channel Communication on Shared DRAM System-on-                         in USENIX Security, 2017.
     Chips,” in DATE, 2025.                                             [59] V. van der Veen, M. Lindorfer, Y. Fratantonio, H. P.
[44] A. Kushwaha, A. Jain, M. Patel, and B. Panda, “Golmaal:                 Pillai, G. Vigna, C. Kruegel, H. Bos, and K. Razavi,
     Thanks to the Secure TimeCache for a Faster DRAM                        “GuardION: Practical Mitigation of DMA-Based Row-
     Covert Channel,” in DRAMSec, 2022.                                      hammer Attacks on ARM,” in DIMVA, 2018.
[45] P. Jattke, V. van der Veen, P. Frigo, S. Gunter, and               [60] R. K. Konoth, M. Oliverio, A. Tatar, D. Andriesse,
     K. Razavi, “BLACKSMITH: Rowhammering in the Fre-                        H. Bos, C. Giuffrida, and K. Razavi, “ZebRAM: Com-
     quency Domain,” in S&P, 2021.                                           prehensive and Compatible Software Protection Against
[46] A. Kogler, J. Juffinger, S. Qazi, Y. Kim, M. Lipp,                      Rowhammer Attacks,” in USENIX OSDI, 2018.
     N. Boichat, E. Shiu, M. Nissler, and D. Gruss, “Half-
     Double: Hammering From the Next Row Over,” in                                             A PPENDIX A
     USENIX Security, 2022.                                                                A RTIFACT A PPENDIX
[47] J. S. Kim, M. Patel, A. G. Yağlıkçı, H. Hassan, R. Azizi,           DRAM bank function recovery tools assume conventional
     L. Orosa, and O. Mutlu, “Revisiting RowHammer: An                  setups with a power-of-two number of identical power-of-
     Experimental Analysis of Modern DRAM Devices and                   two-sized DIMMs (PTID) but fail on asymmetric non-PTID
     Mitigation Techniques,” in ISCA, 2020.                             setups. In this paper, we discover that many non-PTID setups
[48] A. Olgun, F. N. Bostanci, I. E. Yuksel, O. Canpolat,               follow previously unknown conditional DRAM mappings,
     H. Luo, G. F. Oliveira, A. G. Yaglikci, M. Patel, and              where different parts of memory obey different locally valid
     O. Mutlu, “Variable Read Disturbance: An Experimental              linear function sets. This artifact contains DREAMS, the
     Analysis of Temporal Variation in DRAM Read Distur-                first approach to recover and verify DRAM bank addressing
     bance,” in HPCA, 2025.                                             functions on non-PTID setups with such conditionally valid
[49] K. Razavi, B. Gras, E. Bosman, B. Preneel, C. Giuffrida,           function sets.
     and H. Bos, “Flip Feng Shui: Hammering a Needle in
                                                                        A. Description & Requirements
     the Software Stack,” in USENIX Security, 2016.
[50] D. Gruss, M. Lipp, M. Schwarz, D. Genkin, J. Juffinger,               1) How to access: Our original artifact is available
     S. O’Connell, W. Schoechl, and Y. Yarom, “Another Flip             at https://doi.org/10.5281/zenodo.22831587. Updated versions
     in the Wall of Rowhammer Defenses,” in S&P, 2018.                  can be found at https://github.com/isec-tugraz/DREAMS.
[51] H. Luo, A. Olgun, A. G. Yağlıkçı, Y. C. Tuğrul,                    2) Hardware dependencies: Intel or AMD system. Sym-
     S. Rhyner, M. B. Cavlak, J. Lindegger, M. Sadrosadati,             metrical DIMM setup with 1, 2, 4, or 8 identical DIMMs
     and O. Mutlu, “RowPress: Amplifying Read Disturbance               equally distributed over all channels or dual-channel asym-
     in Modern DRAM Chips,” in ISCA, 2023.                              metric setup that meets the following requirements:
[52] J. Juffinger, S. R. Neela, M. Heckel, L. Schwarz,                    • each channel only contains identical DIMMs

     F. Adamsky, and D. Gruss, “Presshammer: Rowhammer                    • each DIMM is power-of-two sized
     and Rowpress without Physical Address Information,” in               • channels can vary in the following properties:
     DIMVA, 2024.                                                           – channel A contains 2x the memory of channel B
[53] A. Kaur, P. Srivastav, and B. Ghoshal, “Flipping Bits Like             – channel A contains 2x the number of ranks of channel
     a Pro: Precise Rowhammering on Embedded Devices,”                         B
     IEEE Embedded Systems Letters, vol. 15, no. 4, pp. 218–                – channel A contains 2x the number of banks of channel
     221, 2023.                                                                B



                                                                   18
   3) Software     dependencies:   Our    scripts  assume              E. Customization
a Ubuntu/Debian based operating system. Secure                           The automated script tests common parameters. Some sys-
Boot      must    be    disabled  to    support   PTEditor             tems may require further tuning of parameters in config.h.
(https://github.com/misc0110/PTEditor).                                Since the automated test varies these parameters, the tool
   4) Benchmarks: None.                                                should then be run manually via make; sudo ./dreams.
                                                                       Note that parameter changes require recompilation.
B. Artifact Installation & Configuration
   Download the zipped artifact file and unzip its contents to
/path/. PTEditor and other dependencies can be installed
via the installation script sudo /path/install.sh.

C. Major Claims
 • (C1): DREAMS achieves comparable performance as
   state-of-the-art bank function recovery tools on PTID
   systems. This is outlined in Section-VII and proven by
   the experiment (E1).
 • (C2): DREAMS can recover conditional bank addressing
   function sets in certain non-PTID setups. This is outlined
   in Section-VI and proven by the experiment (E2).

D. Evaluation
   1) Experiment (E1): [PTID Setup] [15 human-minutes +
5 compute-minutes]: Bank function reverse-engineering and
verification. This should run within a few minutes and produce
a verified function set.
   [Preparation] Disable Secure Boot. Ensure that the PTE-
ditor module is loaded. Equip the system with a power-of-
two number (1, 2, 4, 8) of identical DIMMs that are equally
distributed amongst the channels.
   [Execution] Run sudo /path/run.sh.
   [Results] The output will contain the recovered functions,
a statement whether all functions verified correctly as well as
the runtime of the successful run.
   2) Experiment (E2): [Non-PTID Setup] [20 human-minutes
+ 5 compute-minutes]: Bank function reverse-engineering and
verification. This should produce verified conditional function
sets.
   [Preparation] Disable Secure Boot. Ensure that the PTEd-
itor module is loaded. Equip the system with an asymmetric
DIMM setup that meets the criteria outline in Section A-A2,
e.g.,
 •  different rank:
    – channel A: a single-rank 8 GB DIMM
    – channel B: a dual-rank 8 GB DIMM, or
  • different topology:

    – channel A: a single-rank 8 GB DIMM
    – channel B: a single-rank 16 GB DIMM
   [Execution] Run sudo /path/run.sh.
   [Results] The output will contain the recovered conditional
function sets, a statement whether all functions verified cor-
rectly as well as the runtime of the successful run.



                                                                  19

