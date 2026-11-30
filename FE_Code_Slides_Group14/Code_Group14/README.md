# Code — FE analysis of a 33 kV cable system (Group 14)

NKT 33 kV 1×185/50 mm² XLPE-AL single-core cables in trefoil, buried 1 m deep (350 A, 90 °C).
Group 14: Kutikuppala Jaswanth, Lefebure Tiebert, Miseur Torre.

Versions: **Gmsh 4.15.2**, **GetDP 4.0.0-git-259f4c38** (ONELAB bundle).

## Files: one folder per section of the assignment

```text
1-Cable-selection-and-model-setup/
  parameters.pro           ALL cable, material, excitation, thermal and datasheet data as ONELAB
                           parameters, each with its source tag ([NKT], [NBS], [ASSUMPTION], ...)
  cable.geo                the only geometry and mesh (cables, EM box, soil up to the ground surface)
  mesh_quality.geo         number of triangles and Gmsh's quality (ICN) of a mesh
  Jacobian_Integration.pro course file, unchanged: Jacobians and Gauss rules (all models)
2-Electrodynamic-analysis/
  cable.pro                Section 2: electric problem in the XLPE (+ air void), resolution
                           Electrodynamics_cable, outputs and analytical references
  electrodynamic_formulation.pro   course file, unchanged: function space, weak form, post-processing
3-Magnetoquasistatic-analysis/
  cable.pro                Section 3: a-v magnetic problem (sigma at 20 C), resolution
                           Magnetodynamics_cable, outputs, analytical and IEC 60287 references
  magnetodynamic_formulation.pro   course file, unchanged: a-v function spaces, weak form, post-processing
4-Magnetothermal-analysis/
  cable.pro                Section 4: includes the Section 3 model unchanged, adds the heat equation
                           and the sigma(T) coupling; resolution MagnetoThermal; IEC 60287 thermal ladder
5-Cable-arrangement/
  cable.pro                Section 5: includes the Section 4 model unchanged, adds resolution Ampacity
                           (current for a 90 C hot spot)
2-5/cable.geo              one-line include of the shared geometry (so the Gmsh Run button works)
```

Each `cable.pro` defines the groups, materials, sources, constraints, resolution and outputs for
this cable, then includes the course files. Search a question tag (`Q2.5`, `Q4.7`, ...) in the
`.pro`/`.geo` files to find the code that answers it.

## Run in Gmsh (ONELAB)

**File > Open** the `cable.pro` of a section folder and press **Run**: Gmsh meshes, GetDP solves
with the folder's resolution, the key numbers appear under **Output** and the maps open. If Gmsh asks
for the GetDP executable, select `getdp` (`getdp.exe` on Windows) of the ONELAB bundle. Set
**Output > Directory** = `results/<name>` to keep a run (otherwise `res/` is overwritten).

| Result in the slides | Folder (resolution) | ONELAB setting before **Run** |
|---|---|---|
| Mesh size and quality (Q1.2) | 1 | terminal: `gmsh meshes/gap.msh mesh_quality.geo -nopopup -parse_and_exit` (below) |
| Electric baseline (Q2.1–Q2.7) | 2 (`Electrodynamics_cable`) | defaults |
| Mesh convergence (Q2.3, Q3.5, Q4.3, Q4.7) | 2, 3, 4 | Mesh > Mesh factor = 2, 1, 0.5 (4: linear and σ(T)) |
| Touching trefoil (Q1.2, Q2.2, Q3.4) | 2, 3 | Geometry > Jacket gap = 0 |
| Air void (Q2.5) | 2 | Geometry > Insulation defect = Air void (and Mesh factor 0.5 for the fine run) |
| 9 mm XLPE (Q2.8) | 2 | Geometry > XLPE thickness = 0.009 |
| Frequency (Q2.7, Q3.9, Q3.10) | 2, 3 | Cable > Frequency = 5, 500, 5000 (2); 0.01, 5, 500 (3) |
| Magnetic baseline (Q3.1–Q3.10) | 3 (`Magnetodynamics_cable`) | defaults |
| EM box size (Q3.1, Q3.5) | 3 | Geometry > Electromagnetic half-box = 0.6 |
| Stranded conductor (Q3.2) | 3 | Magnetic > Conductor model = Stranded (also at 500 Hz) |
| Single-point bonding (Q3.3, Q3.10, Q3.11) | 3 | Magnetic > Screen bonding = Single point |
| Thermal, linear (Q4.1–Q4.6) | 4 (`MagnetoThermal`) | Thermal > Conductivity model = Linear |
| Thermal, σ(T) (Q4.7–Q4.9) | 4 (`MagnetoThermal`) | defaults |
| Isothermal ground surface (Q4.5, Q4.6) | 4 | Thermal > Ground surface condition = Isothermal (linear and σ(T)) |
| Heat transfer coefficient (Q4.5, Q4.6) | 4 | Thermal > Surface heat transfer coefficient = 5, 20 (linear and σ(T)) |
| Thermal domain size (Q4.3) | 4 | Thermal > half-width and depth = 10, 40 (linear and σ(T)) |
| Arrangement × bonding, ampacity (Section 5) | 5 (`Ampacity`) | Geometry > Formation = Trefoil / Flat; Jacket gap = 0.5 / 70 (flat); Magnetic > Screen bonding |

## Exact commands (terminal)

Every result in the slides comes from one mesh command and one solve command. `<options>` are the
`-setnumber` options of the tables below; a case passes the options of its mesh to GetDP as well.
`gmsh` and `getdp` are the executables of the ONELAB bundle: put their folder on the PATH or type
their full path. The commands are the same in any terminal (Windows, macOS, Linux).

1. Mesh `<m>`, its size and quality: in `1-Cable-selection-and-model-setup`, with the empty folders
   `meshes` and `results` created there first,

   ```text
   gmsh cable.geo -2 -nt 1 <options> -o meshes/<m>.msh
   gmsh meshes/<m>.msh mesh_quality.geo -nopopup -parse_and_exit > results/mesh_<m>.txt
   ```

2. Case `<c>` on mesh `<m>`: in the section folder of the case (GetDP creates `results/<c>`),

   ```text
   getdp cable.pro -msh ../1-Cable-selection-and-model-setup/meshes/<m>.msh -solve <resolution> -setstring ResultDir results/<c> <options>
   ```

Example, the magnetic baseline: mesh `gap` with no options, then in `3-Magnetoquasistatic-analysis`
`getdp cable.pro -msh ../1-Cable-selection-and-model-setup/meshes/gap.msh -solve Magnetodynamics_cable -setstring ResultDir results/base`.

**Meshes** (folder 1):

| Mesh | Options | Used for |
|---|---|---|
| `gap` | — | default (Q1.2, all baselines) |
| `touching` | `-setnumber JacketGap 0` | Q1.2, Q2.2, Q3.4 |
| `coarse` / `fine` | `-setnumber MeshFactor 2` / `0.5` | Q2.3, Q3.5, Q4.3 |
| `thick` | `-setnumber tXLPE 0.009` | Q2.8 |
| `defect` / `defect-fine` | `-setnumber Flag_Defect 1` (fine: also `-setnumber MeshFactor 0.5`) | Q2.5 |
| `box06` | `-setnumber OuterBox 0.6` | Q3.1, Q3.5 |
| `dom10` / `dom40` | `-setnumber ThermalHalfWidth 10 -setnumber ThermalDepth 10` (40: both 40) | Q4.3 |
| `flat` / `flat70` | `-setnumber Formation 1` (70: also `-setnumber JacketGap 70`) | Section 5 |

**Cases** (results in `<folder>/results/<case>/`; options of the mesh not repeated):

| Folder, resolution | Case: mesh, extra options | Questions |
|---|---|---|
| 2, `Electrodynamics_cable` | `gap`: gap · `touching`: touching · `coarse`: coarse · `fine`: fine · `defect`: defect · `defect-fine`: defect-fine · `thick`: thick · `f5`, `f500`, `f5000`: gap, `-setnumber Freq 5` (500, 5000) | Q2.1–Q2.8 |
| 3, `Magnetodynamics_cable` | `base`: gap · `stranded`: gap, `-setnumber Flag_Conductor 1` · `stranded-f500`: same + `-setnumber Freq 500` · `single`: gap, `-setnumber Flag_Bonding 1` · `touching`: touching · `coarse`: coarse · `fine`: fine · `box06`: box06 · `f0.01`, `f5`, `f500`: gap, `-setnumber Freq 0.01` (5, 500) | Q3.1–Q3.11 |
| 4, `MagnetoThermal` | `lin`: gap, `-setnumber Flag_NL 0` · `nl`: gap · `lin-iso`: gap, `-setnumber Flag_NL 0 -setnumber Flag_SurfaceBC 1` · `nl-iso`: gap, `-setnumber Flag_SurfaceBC 1` · `lin-h5`, `lin-h20`: gap, `-setnumber Flag_NL 0 -setnumber hConv 5` (20) · `lin-coarse`: coarse, `-setnumber Flag_NL 0` · `lin-fine`: fine, `-setnumber Flag_NL 0` · `lin-dom10`: dom10, `-setnumber Flag_NL 0` · `lin-dom40`: dom40, `-setnumber Flag_NL 0` · `nl-h5`, `nl-h20`: gap, `-setnumber hConv 5` (20) · `nl-coarse`: coarse · `nl-fine`: fine · `nl-dom10`: dom10 · `nl-dom40`: dom40 | Q4.1–Q4.9 |
| 5, `Ampacity` | `trefoil`: gap · `trefoil-sp`: gap, `-setnumber Flag_Bonding 1` · `flat`: flat · `flat-sp`: flat, `-setnumber Flag_Bonding 1` · `flat70`: flat70 · `flat70-sp`: flat70, `-setnumber Flag_Bonding 1` | Section 5 |

All 12 meshes and 43 cases take about 25 minutes on a laptop.

## Where the results appear

Each run shows its key values under **Output** in Gmsh and writes, in its result directory, the FE
values (`*.dat`, GetDP `Format Table`), the field maps (`*.pos`) and `references.txt` (analytical and
IEC 60287 references and the comparisons within that run). A change between two cases in the slides is
`100 (a/b − 1)` of the values printed by those two cases.

## Use of AI tools

Codex (OpenAI) helped with the Section 1 geometry fixes and repository cleanup. Claude Code
(Anthropic) helped write the defect geometry, the `cable.pro` files around the course
formulation files, the printed references, the run commands in this README, the report text and the slides.
All results were rerun locally with the versions above and checked against analytical formulas,
IEC 60287 and the datasheet. We are responsible for all code and results.
