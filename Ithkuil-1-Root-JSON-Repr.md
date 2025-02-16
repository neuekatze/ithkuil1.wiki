# Encoding Ithkuil I roots/affixes into JSON

Here is the basic Ithkuil root table.

<table border="1" cellpadding="0" cellspacing="0">
<tbody><tr>
<td colspan="4" valign="top" width="739"><p align="center">[ROOT]  [ROOT NAME]</p></td>
</tr>
<tr>
<td colspan="2" valign="top" width="370"><p align="center">INFORMAL Stems</p></td>
<td colspan="2" valign="top" width="370"><p align="center">FORMAL Stems</p></td>
</tr>
<tr>
<td colspan="2" valign="top" width="370"><p>1. IP1S1</p></td>
<td colspan="2" valign="top" width="370"><p>1. FP1S1</p></td>
</tr>
<tr>
<td colspan="2" valign="top" width="370"><p>2. IP1S2</p></td>
<td colspan="2" valign="top" width="370"><p>2. FP1S2</p></td>
</tr>
<tr>
<td colspan="2" valign="top" width="370"><p>3. IP1S3</p></td>
<td colspan="2" valign="top" width="370"><p>3. FP1S3</p></td>
</tr>
<tr>
<td colspan="2" valign="top" width="370"><p align="center">COMPLEMENTARY Stems</p></td>
<td colspan="2" valign="top" width="370"><p align="center">COMPLEMENTARY Stems</p></td>
</tr>
<tr>
<td valign="top" width="185"><p>1. IP2S1</p></td>
<td valign="top" width="185"><p>1. IP3S1</p></td>
<td valign="top" width="185"><p>1. FP2S1</p></td>
<td valign="top" width="185"><p>1. FP3S1</p></td>
</tr>
<tr>
<td valign="top" width="185"><p>2. IP2S2</p></td>
<td valign="top" width="185"><p>2. IP3S2</p></td>
<td valign="top" width="185"><p>2. FP2S2</p></td>
<td valign="top" width="185"><p>2. FP3S2</p></td>
</tr>
<tr>
<td valign="top" width="185"><p>3. IP2S3</p></td>
<td valign="top" width="185"><p>3. IP3S3</p></td>
<td valign="top" width="185"><p>3. FP2S3</p></td>
<td valign="top" width="185"><p>3. FP3S3</p></td>
</tr>
</tbody></table>

The root table is split into two **formalities**, then into three **patterns**, then into three **stems** in a total of **18 stems**. In this page, I will use these shortenings to refer to specific stems:
* `I`: informal, `F`: formal
* `P1, P2, P3`: patterns
* `S1, S2, S3`: stems

so **`IP2S3`** is **informal pattern 2 stem 3**.

We could also omit the pattern, the stem and the formality however we desire like this:

* `IP3` can refer to any informal pattern 3 regardless of stem
* `FS1` can refer to any formal stem 3 regardless of pattern 
* `P1S2` can refer to any pattern 1 stem 2 regardless of formality
* etc.


To encode this to JSON, one should put the name of the root, then one should first encode the biliteral root in an array with the first and second chunk of the root seperate (both lowercase). Then it should list each pattern as an array with 3 stems each. The patterns being `ip1, ip2, ip3, fp1, fp2, fp3`. The optional string `note` and `deriv` keys specify note about the root and example derivations respectively.


<details>
  <summary>Click to see JSON</summary>
<pre><code>
{
  "name": "NAME",
  "root": [
    "n",
    "k"
  ],
  "formality": true,
  "ip1": [
    "IP1S1",
    "IP1S2",
    "IP1S3"
  ],
  "ip2": [
    "IP2S1",
    "IP2S2",
    "IP2S3"
  ],
  "ip3": [
    "IP3S1",
    "IP3S2",
    "IP3S3"
  ],
  "fp1": [
    "FP1S1",
    "FP1S2",
    "FP1S3"
  ],
  "fp2": [
    "FP2S1",
    "FP2S2",
    "FP2S3"
  ],
  "fp3": [
    "FP3S1",
    "FP3S2",
    "FP3S3"
  ]
}
</code></pre>
</details>

There is also the boolean value of `formality` that specifies if a root makes a distinction of formality. If it doesnt, then formal pattern values are omitted. Here is an example of a root that doesnt have a specified formality:

<table border="1" cellpadding="0" cellspacing="0">
<tbody><tr>
<td colspan="3" valign="top" width="739"><p align="center">N-S   ‘SEVEN’</p></td>
</tr>
<tr>
<td colspan="2" valign="top" width="370"><p align="center">INFORMAL Stems</p></td>
<td valign="top" width="370"><p align="center">FORMAL Stems</p></td>
</tr>
<tr>
<td colspan="2" valign="top" width="370"><p>1. 7 in number</p></td>
<td rowspan="7" valign="top" width="370"><p>FORMAL stems for this 
root have the same meanings as the    INFORMAL stems except that they 
are applied in official, authorized,    permanent contexts as described 
in Section 3.7</p></td>
</tr>
<tr>
<td colspan="2" valign="top" width="370"><p>2. sevenfold</p></td>
</tr>
<tr>
<td colspan="2" valign="top" width="370"><p>3. seventh</p></td>
</tr>
<tr>
<td colspan="2" valign="top" width="370"><p align="center">COMPLEMENTARY Stems</p></td>
</tr>
<tr>
<td valign="top" width="185"><p>1. 7x</p></td>
<td valign="top" width="185"><p>1. x/7</p></td>
</tr>
<tr>
<td valign="top" width="185"><p>2. be/make/do 7 times</p></td>
<td valign="top" width="185"><p>2. divide into 7 parts</p></td>
</tr>
<tr>
<td valign="top" width="185"><p>3. x<sup>7</sup></p></td>
<td valign="top" width="185"><p>3. x<sup>-7</sup></p></td>
</tr>
</tbody></table>


If the pattern 2 and pattern 3 are defined only using one sentence like this example, then the corresponding json pattern key is turned into a string which contains that definition.

<table border="1" cellpadding="0" cellspacing="0">
<tbody><tr>
<td colspan="4" valign="top" width="739"><p align="center">P-C   ‘GROWTH/CULTIVATION/HUSBANDRY’</p></td>
</tr>
<tr>
<td colspan="2" valign="top" width="370"><p align="center">INFORMAL Stems</p></td>
<td colspan="2" valign="top" width="370"><p align="center">FORMAL Stems</p></td>
</tr>
<tr>
<td colspan="2" valign="top" width="370"><p>1. growth</p></td>
<td colspan="2" valign="top" width="370"><p>1. growth (plant)</p></td>
</tr>
<tr>
<td colspan="2" valign="top" width="370"><p>2. function as guardian</p></td>
<td colspan="2" valign="top" width="370"><p>2. cultivate</p></td>
</tr>
<tr>
<td colspan="2" valign="top" width="370"><p>3. nurture</p></td>
<td colspan="2" valign="top" width="370"><p>3. to garden</p></td>
</tr>
<tr>
<td colspan="2" valign="top" width="370"><p align="center">COMPLEMENTARY Stems</p></td>
<td colspan="2" valign="top" width="370"><p align="center">COMPLEMENTARY Stems</p></td>
</tr>
<tr>
<td valign="top" width="185"><p>Same as above 3 stems referring    to act itself</p></td>
<td valign="top" width="185"><p>Same as above 3 stems referring    to (anticipated) result/effect</p></td>
<td valign="top" width="185"><p>Same as above 3 stems referring    to act itself</p></td>
<td valign="top" width="185"><p>Same as above 3 stems referring    to (anticipated) result/effect</p></td>
</tr>
</tbody></table>



## Appendix roots
Appendix roots are roots that depend on other roots to be defined. Here is how they are typically listed in the Ithkuil I lexicon:
```
The stem pattern for the following Class 9 roots are identical to the pattern for the Class 6 root N-Ġ ‘LIQUID/FLUID:
SK-P’    ‘paint’
Ŗ-T’     ‘oil (fatty liquid derived from plants/animals)’
Ŗ-K’     ‘honey’
Ŗ-Q’     ‘vinegar’
Ļ-P’      acetone           
Ļ-T’      alcohol, grain             
Ļ-K’      alcohol, wood
Ļ-Q’      ammonia
PL-P’     iodine         
PL-T’     mercury
PL-K’     brine                 aqueous sodium chloride solution
PL-Q’     benzene
TL-P’     lye or soda lye       sodium hydroxide
TL-T’     formalin              aqueous formaldehyde solution
TL-K’     rubbing alcohol       isopropyl alcohol
TL-Q’     methanol              methyl alcohol
```

It's tedious work to manually write so many root tables based on the same root, (unless you use an AI to automatically do that?), so we list it only using `name`, `root` and `base` (the root it's based on). Here is the root for paint as an example

<details>
  <summary>Click to see JSON</summary>
<pre><code>
{
  "name": "PAINT",
  "root": [
    "sk",
    "p'"
  ],
  "base": [
    "n",
    "ġ"
  ]
}
</code></pre>
</details>

## SSD Derivation

SSD is a special affix whose meaning is specific to each root. Think of it as 10 more stems that add meaning to the existing stems. They are listed under some roots like this:

> SSD Suffix = -V<sub>1</sub><b>t’</b> used as follows: 1) meat of fruit, 2) seed within fruit, 3) rind, 4) juice, 5) flavor, 6) odor of fruit, 7) oil, 8) [unassigned/specific to individual root] 9) fermented juice, i.e., wine

These degrees are added to the normal root under the array `ssd` like this. Unallocated/unassigned degrees are listed as empty strings.
```
"ssd": {
      "all": ["meat of fruit", "seed within fruit", "rind", ...]
    }
```
The reason why we don't just list the degrees directly is because some roots have SSDs that apply to specific stems. (In the example above this is not true so `all` is used.) For example:
```
SSD derivatives for Informal Stem 1: awl, pliers, screwdriver, wrench, pick, shovel/spade, chisel, file, stick/pole/bar
SSD derivatives for Informal Stem 2:  wheel, jack, wedge, fulcrum, pulley, sling, lever, gear, spool
```
In that case, we follow the shortenings I listed but in lowercase and add them like this:
```
"ssd": {
      "is1": ["awl", "pliers", "screwdriver", ...]
      "is2": ["wheel", "jack", "wedge", ...]
    }
```
<details>

## Affixes

Here is an example of an affix:

<table width="75%" border="1" cellpadding="3">
  <tbody><tr> 
    <td width="11%">-V<sub>0</sub><font face="Arial, Helvetica, sans-serif"><strong>ll</strong></font></td>
    <td width="7%" bgcolor="#CCCCCC"> <div align="center"><strong>FRQ</strong></div></td>
    <td width="82%">Degree Of Frequency</td>
  </tr>
  <tr> 
    <td><font size="2">Degree 1</font></td>
    <td colspan="2"><font size="2" face="Arial, Helvetica, sans-serif">never</font></td>
  </tr>
  <tr> 
    <td><font size="2">Degree 2</font></td>
    <td colspan="2"><font size="2" face="Arial, Helvetica, sans-serif">rare / 
      hardly ever / once in a great while; rarely / almost unheard of</font></td>
  </tr>
  <tr> 
    <td><font size="2">Degree 3</font></td>
    <td colspan="2"><font size="2" face="Arial, Helvetica, sans-serif">infrequent; 
      seldom / infrequently</font></td>
  </tr>
  <tr> 
    <td><font size="2">Degree 4</font></td>
    <td colspan="2"><font size="2" face="Arial, Helvetica, sans-serif">now and 
      then / from time to time / off and on / every so often / now and again occasionally 
      / sometimes</font></td>
  </tr>
  <tr> 
    <td><font size="2">Degree 5</font></td>
    <td colspan="2"><font size="2" face="Arial, Helvetica, sans-serif">frequent; 
      frequently / often</font></td>
  </tr>
  <tr> 
    <td><font size="2">Degree 6</font></td>
    <td colspan="2"><font size="2" face="Arial, Helvetica, sans-serif">usual; 
      usually / customarily / generally</font></td>
  </tr>
  <tr> 
    <td><font size="2">Degree 7</font></td>
    <td colspan="2"><font size="2" face="Arial, Helvetica, sans-serif">almost 
      always / rarely fail to / routinely</font></td>
  </tr>
  <tr> 
    <td><font size="2">Degree 8 </font></td>
    <td colspan="2"><font size="2" face="Arial, Helvetica, sans-serif">ever-faithful 
      / unwavering; always / every time / without fail / like clockwork / never 
      fail to</font></td>
  </tr>
  <tr> 
    <td><font size="2">Degree 9</font></td>
    <td colspan="2"><font size="2" face="Arial, Helvetica, sans-serif">constant 
      / continuous; constantly / continuously / all the time</font></td>
  </tr>
</tbody></table>

As we can see, this suffix has the consonant `ll`, affix type 0, code **FRQ** and name "Degree Of Frequency" and has 9 degrees. So we encode those using `suffix`, `type`, `code`, `name` and the array `degree` respectively.

<details>
  <summary>Click to see JSON</summary>
<pre><code>
{
  "suffix": "ll",
  "type": 0,
  "code": "FRQ",
  "name": "Degree of Frequency",
  "degree": [
    "1",
    "2",
    "3",
    "4",
    "5",
    "6",
    "7",
    "8",
    "9"
  ]
}
</code></pre>
</details> 

## Extra

These are the standard Unicode representations of Ithkuil I consonants: `bcċčçdḑfgġǧhḩjǰkķlļłmnņpqq̌rŗřsșštţvwxx̧yy̌zżžᶎƶ'ʰ`
