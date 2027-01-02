---
layout: page
---
# BRAINCELL
<img src="assets/neurons.jpg" alt="Detailed Visualization of Neurons" loading="lazy">

#### Introducing BRAINCELL 1.0, a computation platform for biophysical exploration of brain cells and their environment, on the scale from nanometeres to hundreds of microns. 
**BRAINCELL** combines theoretical aspects of computational neuroscience with real-world aspects of cell and tissue physiology of the brain, including the capacity to replicate some common experimental designs. The immersive modelling environment enables neuroscientists and neurologists to investigate brain cellular mechanisms and assess the physiological effects of experimental or therapeutic interventions.

**New and Advanced:** Building upon the acclaimed NEURON simulation environment at its core, **BRAINCELL**   
- introduces stochastic morphogenesis and other probabilistic features of cell morphology and function;
- provides freeze, storage, and resumption of the planned or ongoing simulation experiments at any time point, with all current parameters and outputs recalled;
- delivers dynamic interactions of cell physiology with local extracellular environment including ion balances and fluxes;
- enables modelling of non-synaptic connections, such as gap junctions;
- simulates release, extracellular diffusion and uptake of neurotransmitter(s) from multiple designated cell release sites;     
- enables modelling of inter-cellular communications in brain neuropil, such as a diffusion-driven interaction between astrocytes and neurons;
- incorporates all intracellular and cell membrane mechanisms available in NEURON models and databases;  
- adopts all common brain cell databases for cell model import.



#### What is new in version 2027.01
{: #what-is-new-in-version-202701}

Released in January 2027. Details are in the [User Guide]({% link assets/BRAINCELL_User_Guide_2027.01.pdf %}), sections 1.2 and 1.3. To download: [Tools Page]({% link tools.md %}). Version 2026.03, used in the published paper, [stays available]({% link tools.md %}).

**Several cells in one model**

- Neurons and astrocytes work together as equal cells. Any of them can be clamped, stimulated, bleached and given its own biophysics.
- Synapses, gap junctions and random synaptic inputs between and on any cells.
- A whole model can be saved as one readable text file (scene) and built again from it.
- Multi-cell models can be exported and loaded again as many times as needed. They use several processor cores automatically.

**Ions and transmitters**

- K+, Na+, Cl-, glutamate and GABA can diffuse together in one extracellular space around all cells.
- Models with a closed ion balance: a report that shows where each ion went, cell swelling, background tissue.

**Myelin, nerve and glia**

- Myelin on the axon of any neuron, with a separate glial cell for each internode.
- Several axons in one nerve with common extracellular K+, oligodendrocytes, and astrocytes at the nodes of Ranvier.
- Pulse trains, blockers of channels and pumps for a chosen time, conduction velocity.

**Gap junctions and calcium**

- IP3 and Ca2+ can pass between cells through gap junctions, so a calcium signal can spread from one astrocyte to the next.
- IP3 can diffuse along the processes of a cell.
- Gap junctions inside an astrocyte can be placed only where its processes touch.

**Cells from databases**

- Search and download from NeuroMorpho.org inside BrainCell.
- Neurons, astrocytes and synapses from the MICrONS data set.

**Without the graphical interface**

- Models can be built and run from the command line on Linux.

**NEURON 8.2 and NEURON 9**

- BrainCell works with both. NEURON 9 uses other random numbers, so models with random places or random inputs give slightly different results in the two versions. Without randomness the results are the same.

**Speed**

- On Windows the mechanisms are compiled with optimization, so many simulations are faster, especially with NEURON 9.

**Documentation and checks**

- A new User Guide with a reference of the windows and step-by-step examples.
- An automatic check of the program: `_Testing/auto/run_tests.bat`.

##### Corrected: the results of older models can change

- Temperature: astrocytes are loaded and exported at 34 °C (before: 6.3 °C).
- Calcium and IP3 dynamics (`cadifus`): the rates of IP3 production and removal, the resting IP3.
- Glutamate transporter (`GluTrans`) and GABA transporters (`GAT1_Bicho`, `GAT1_current`).
- Diffusion of K+ and Na+ inside the cell (`kdifl`, `nadifl`) and of K+ around the myelinated axon.
- Myelinated axon: size of the initial segment, channels of the soma and dendrites, the K+ gate of the nodes of Ranvier.
- Gap junctions inside an astrocyte are connected to the chosen partner and follow its voltage. `Gap40`, `Gap43`, `Gap45`: -85 mV on the other side by default (before: 0 mV).
- Local field potential: computed from the total membrane current, in microvolts; leaves and spines are included, the current of gap junctions is not a source.
- Extracellular K+ near thick parts of the cell was too high.
- Start concentrations of Cl-, glutamate, GABA and ATP.

##### After the update

- If you update the files yourself, without the installer, close BrainCell and run `build_mechs.bat`.
- Exported models keep their own copy of the mechanisms. Load them into BrainCell and export them again to get the corrections.

#### Installation and Documentation 
You have to register on [Neuroalgebra Forum](https://forum.neuroalgebra.net/) to install and explore BRAINCELL. 
From installation to simulations to output analyses, our in-depth user manual provides the guidance you need to 
harness the full potential of BRAINCELL: User Guide as a [PDF file]({% link assets/BRAINCELL_User_Guide_2027.01.pdf %}) or an [HTML page]({% link assets/BRAINCELL_User_Guide_2027.01.html %}). 
For detailed installation instructions please refer to our [Tools Page]({% link tools.md %}).

#### Support
Our commitment to your research extends beyond software provision. Please consult our [Support Page]({% link support.md %}).

#### Building Realistic Cell Models - Notes on Key Steps 
- **Basic cell morphology**: Start by importing a 3D reconstructed tree of principal cell processes from neuromorpho.org, another database, or create your own.
- **Real-world morphometrics on the nanoscale**: Establish or adopt statistical properties of cell nanostructures unattainable for direct reconstruction, such as dendritic spines or astrocyte protrusions.    
- **Stochastic generation of cellular nanostructures**: Leverage BRAINCELL capability to generate large populations of synapses, dendritic spines, or nanoscopic astroglial processes, ensuring their statistical properties align with real-word statistics.
- **Tissue volume fraction**: To correctly represent the extracellular environment, define experimentally or adopt the distributions of tissue volume fraction occupied by glia and neurons.
- **Membrane surface density**: To correctly model the dynamic interactions inside and outside cells, define experimentally or adopt the distributions of cell membrane surface areas.
- **Functional and parametric data**: Enrich your cell models by integrating functional data such as I-V curves, electrical response characteristics, intracellular ion dynamics, neurotransmitter diffusion and uptake parameters, etc.

Embrace the power of **BRAINCELL** and embark on a journey to unlock the brain machinery through its precise simulation and deeper understanding, on multiple scales.

