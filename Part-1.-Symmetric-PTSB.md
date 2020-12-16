# **Symmetric PTSB: use two IRCs as reaction coordinates** 

Instead of using geometric parameters (bond length, bond angle or dihedral angle) as reaction coordinates ([**1**][sec1]), we use intrinsic reaction coordinate (IRC) to redefine two axes ([**2**][sec2]) in a reaction with symmetric post-transition-state bifurcation (PTSB).

In the first part ([**1**][sec1]), we briefly review how to make a potential energy curve/surface (PEC/PES) by using geometric parameters. It is an intuitive way to image a chemical reaction, such as breaking a covalent bond of a hydrogen molecule ([**1.1**][sec1-1]). Or, a famous linear exchange reaction, H<sub>2</sub>+H, results a two-dimensional PES ([**1.2**][sec1-2])

However, PTSB usually has more than one dominant geometric parameters within a reaction coordinates, such that above traditional methods is not sufficient to capture important topographic characters of its PES. For symmetric PTSB, the IRC of TS1 ends at TS2, where it is a good choice to use two IRCs to define reaction coordinates in ([**2**][sec2]).

[sec1]:#1-reaction-coordinate-geometric-parameters
[sec1-1]:#one-dimensional-case-hsub2sub-dissociation
[sec1-2]:#12-two-dimensional-case-hsub2subh-exchange-reaction
[sec2]:#2-reaction-coordinates-intrinsic-reaction-coordinates-of-ts1-and-ts2

---

### **Table of content**
- [**Symmetric PTSB: use two IRCs as reaction coordinates**](#symmetric-ptsb-use-two-ircs-as-reaction-coordinates)
    - [**Table of content**](#table-of-content)
  - [**1. Reaction coordinate: geometric parameters**](#1-reaction-coordinate-geometric-parameters)
    - [**1.1. One-dimensional case: H<sub>2</sub>  dissociation**](#11-one-dimensional-case-hsub2sub--dissociation)
    - [**1.2. Two-dimensional case: H<sub>2</sub>+H exchange reaction**](#12-two-dimensional-case-hsub2subh-exchange-reaction)
  - [**2. Reaction coordinates: intrinsic reaction coordinates of TS1 and TS2**](#2-reaction-coordinates-intrinsic-reaction-coordinates-of-ts1-and-ts2)
   
---

## **1. Reaction coordinate: geometric parameters**
Here, we review and demonstrate rigid scan for one- and two-dimensional cases. In standard electronic structure packages (i.e. Gaussian or Q-Chem), rigid scan is a built-in function. You can choose this built-in function or use the following code to build a PEC/PES.

### **1.1. One-dimensional case: H<sub>2</sub>  dissociation** 
- Code:
  1. [`run1DBond`: generate explicit grid points](https://github.com/HHChuang/EST-tool/blob/master/run1DBond)
  2. [`checkGau`: extract energies](https://github.com/HHChuang/EST-tool/blob/master/checkGau) 
- Generate Gaussian input files by script `run1DBond`, and then calculate electronic structure by *Gaussian16*. 
  1. Set up initial bond/final bond length (i.e., the value of Ri and Rf in the following screenshot), and also decide how many steps.  
     - <div style='float: center'>
            <img style='width: 200px' src="./Fig/run1DBond.png"></img>
        </div>
  2. Extract energy from each points and then collect them to form a PEC by `checkGau`
       - PATH of rawdata: [https://github.com/HHChuang/2DPES_PTSB/tree/master/run/Part1_symmetric/H2](https://github.com/HHChuang/2DPES_PTSB/tree/master/run/Part1_symmetric/H2)
       - Syntax of extracting energies:
            ```  
            ]$ checkGau all 
            ```
       - The output names SP.dat, which has varied explicit energies with different H-H bond length.
       - <div style='float: center'>
            <img style='width: 400px' src="./Fig/checkGau_H2.png"></img>
        </div>
       
  3. Resulting PEC of H<sub>2</sub> dissociation is shown below. 
     - <div style='float: center'>
            <img style='width: 300px' src="./Fig/H2_PEC.png"></img>
        </div> 
    <!-- important interpretation: 1. dissociation energy, 2. curvature in the well -->
    
### **1.2. Two-dimensional case: H<sub>2</sub>+H exchange reaction** 
Here, we test the built-in function in *Gaussian16* to generate a PES with rigid scan. By defining two reaction coordinates as the two bond lengths of a linear H<sub>2</sub> + H exchange reaction, a 2D-PES can be generated. 
- PATH of rawdata: [https://github.com/HHChuang/2DPES_PTSB/tree/master/run/Part1_symmetric/H2_H](https://github.com/HHChuang/2DPES_PTSB/tree/master/run/Part1_symmetric/H2_H)
- 2D-PES is shown below. (Cite figures from doi : 10.6342/NTU20201503)
  - The first reaction coordinate (x-axis) is the bond length between H1-H2, and the second one (y-axis) is H2-H3. 
  - Left: contour, right: 3D plot with z-axis as its energy. 
    - <div style='float: center'>
            <img style='width: 400px' src="./Fig/H2_H_PES.png"></img>
        </div> 
- Compare different cut of one-dimensional slices. (Cite figures from doi : 10.6342/NTU20201503)
  - Top: cut at H2-H3 at 0.7 angstrom, bottom: minimum energy path is the IRC in this plot. 
    - <div style='float: center'>             
            <img style='width: 300px' src="./Fig/H2_H_PEC.png"></img>
        </div> 
---    

## **2. Reaction coordinates: intrinsic reaction coordinates of TS1 and TS2** 
- c.f. Section 2.1 of [JCTC 2020, 16, 4050.](https://pubs.acs.org/doi/10.1021/acs.jctc.0c00172)
- Mechanism of methoxyl radical isomerization.
    - <div style='float: center'>
        <img style='width: 400px' src="./Fig/H3CO_mech.png"></img>
    </div>
- Detail processes to generate a 2D-PES of symmetric PTSB. 
  - **Outline:** 
    1. **Generate IRCs for both TSs, and the IRC of TS1 leads to TS2.** 
    2. **Align the structures of IRCs.** 
    3. **Calculate structure difference.**
    4. **Generate structures on this symmetric 2D-PES grid and obtains the PES accordingly.**
  - PATH of rawdata: [https://github.com/HHChuang/2DPES_PTSB/tree/master/run/Part1_symmetric/H3CO](https://github.com/HHChuang/2DPES_PTSB/tree/master/run/Part1_symmetric/H3CO) 
  1. Generate IRC for both TSs, and the IRC for TS1 leads to TS2 . 
     - Code: 
      1.  [`runIRC`: brute force add more grid points of an IRC](https://github.com/HHChuang/EST-tool/blob/master/runIRC)
      2.  [`checkGau`: extract energies](https://github.com/HHChuang/EST-tool/blob/master/checkGau)  
  2. Align the structures of IRCs. 
     - Code: 
       1. rot.py  
  3. Calculate structures difference. 
     - Code: 
       1.   getCoord
       2.   getIRCstruc 
       3.   rev1Dstruc
  4. Generate structures on this symmetric 2D-PES grid and obtains the PES accordingly.
    - Code: 
      1. getPESwStruc
      2. plot2DPES.py  
 
    
- Resulting PES in its 3D plot and contour. (Cite figures from [JCTC 2020, 16, 4050.](https://pubs.acs.org/doi/10.1021/acs.jctc.0c00172))
    - <div style='float: center'>
        <img style='width: 300px' src="./Fig/H3CO_3D.png"></img>
      </div>

    - <div style='float: center'>
        <img style='width: 300px' src="./Fig/H3CO_contour.png"></img>
    </div>
