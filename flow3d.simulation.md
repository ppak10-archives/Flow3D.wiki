# flow3d.simulation package

## Submodules

## flow3d.simulation.base module

### *class* flow3d.simulation.base.SimulationBase(version=0, verbose=False, \*\*kwargs)

Bases: `object`

Base file for simulation class.

## flow3d.simulation.huggingface module

### *class* flow3d.simulation.huggingface.SimulationHuggingFace

Bases: `object`

Runs methods for huggingface related calls

#### create_flslnk_dataset(npz_dir_path='flslnk_npz', dataset_path='flslnk_dataset', delete_output=True, delete_source=True, zip_output=True, \*\*kwargs)

#### upload_flslnk_dataset(dataset_id, config_name=None, split=None, dataset_path='flslnk_dataset', keep_in_memory=None, delete_source=True, \*\*kwargs)

## flow3d.simulation.measurements module

### *class* flow3d.simulation.measurements.SimulationMeasurements

Bases: `object`

Methods for obtaining simulation measurements

#### generate_melt_pool_dimensions(npz_dir_path='flslnk_npz')

Provides depth, width, and length measurements of melt pool based on
output (“pressure”, “temperature”, “fraction_of_fluid”) threshold.

#### generate_melt_pool_measurements(npz_dir_path='flslnk_npz', num_proc=1, \*\*kwargs)

Provides depth, width, and length measurements of melt pool based on
output (“pressure”, “temperature”, “fraction_of_fluid”) threshold.

#### prepare_melt_pool_measurements(npz_dir_path='flslnk_npz', regenerate_mesh_x_y_z=False, \*\*kwargs)

Initialize view folders, unzip npz folder, and create mesh_x_y_z file.
``
simulation/
├─ measurements/
│  ├─ melt_pool/
│  │  ├─ fraction_of_fluid/
│  │  ├─ liquid_label/
│  │  ├─ pressure/
│  │  ├─ temperature/
│  │  │  ├─ 00000001.npz
│  │  ├─ temperature.csv
...
``

## flow3d.simulation.name module

### *class* flow3d.simulation.name.SimulationName(name=None, filename='simulation', \*\*kwargs)

Bases: `object`

Class for handling simulation name

#### generate_name_v0(power=None, velocity=None, beam_diameter=None, mesh_size=None)

#### *static* update_name(func)

Decorator for updating simulation name for when process parameters have
changed.

@param func: Method where process parameters have changed within class.

## flow3d.simulation.parameters module

### *class* flow3d.simulation.parameters.SimulationParameters(\*\*kwargs)

Bases: `object`

Class for defining simulation parameters.

#### cgs(parameter: str)

Converts metric process parameter to centimeter-gram-second units.

#### set_adaptive_domain()

Sets the mesh and fluid regions based on expected melt pool size.

## flow3d.simulation.post_processing module

### *class* flow3d.simulation.post_processing.SimulationPostProcessing

Bases: `object`

Run methods file for simulation class.

#### chunk_flslnk(chunk_dir_path='flslnk_chunks', delete_output=True, delete_source=True, zip_output=True, \*\*kwargs)

#### df_to_numpy(df)

#### flslnk_chunk_to_npz(chunk_dir_path='flslnk_chunks', npz_dir_path='flslnk_npz', delete_output=True, delete_source=True, zip_output=True, \*\*kwargs)

#### guipost(delete_output=True, delete_source=True, zip_output=True, \*\*kwargs)

Creates and zips flslnk.tmp file.

@param simulation: Simulation
@param delete_output: Deletes raw output flsgrf.simulation file -> True
@param zip_output: Zips flsgrf.simulation file -> True

@param working_dir: Sets working directory to simulation.name.

## flow3d.simulation.prepin module

### *class* flow3d.simulation.prepin.SimulationPrepin(template_id='S31603', template_id_type='UNS', use_template=True, \*\*kwargs)

Bases: `object`

Base class for creating prepin files given process parameters.

#### build_from_template()

Create prepin file text content given template configurations.

#### *static* update_prepin_file_content(func)

Decorator for updating prepin file content when process parameters have
changed.

@param func: Method where process parameters have changed within class.

## flow3d.simulation.run module

### *class* flow3d.simulation.run.SimulationRun

Bases: `object`

Run methods file for simulation class.

#### runhyd(delete_output=True, zip_output=True, \*\*kwargs)

Open runhyd subprocess and zip output

@param delete_output: Deletes raw output flsgrf.simulation file
@param zip_output: Zips flsgrf.simulation file

@param working_dir: Sets working directory to simulation.name.

## flow3d.simulation.status module

### *class* flow3d.simulation.status.SimulationStatus

Bases: `object`

Static methods for determining simulation status

#### check_status(simulation_dir_path)

Provides status object of simulation.

## flow3d.simulation.view module

### *class* flow3d.simulation.view.SimulationView

Bases: `object`

Methods to slice and rotate meshes of flsnk .npz files for visualization,
and measurement.

#### generate_views(views=['isometric', 'cross_section_xy', 'cross_section_xz', 'cross_section_yz'], npz_dir_path='flslnk_npz', num_proc=1, \*\*kwargs)

Generates the .npz files for a specific view (i.e. cross_section_x)
for all simulation timesteps.

#### prepare_views(views=['isometric', 'cross_section_xy', 'cross_section_xz', 'cross_section_yz'], npz_dir_path='flslnk_npz', regenerate_mesh_x_y_z=False, \*\*kwargs)

Initialize view folders, unzip npz folder, and create mesh_x_y_z file.

#### view_cross_section_xy(example, index)

Generates the cross_section along the x axis, cut with the xy plane,
from fluid_region_z_end.
Assumes that the working directory is the changed to the simulation

#### view_cross_section_xz(example, index)

Generates the cross_section along the x axis, cut with xz plane, using y
axis midpoint. Assumes that the working directory is the changed to the
simulation

#### view_cross_section_yz(example, index)

Generates the cross_section along the y axis, cut with the yz plane,
using x axis midpoint. Assumes that the working directory is the
changed to the simulation

#### view_isometric(example, index, \*\*kwargs)

## flow3d.simulation.visualizations module

### *class* flow3d.simulation.visualizations.SimulationVisualizations

Bases: `object`

#### generate_views_visualizations(views=['isometric', 'cross_section_xy', 'cross_section_xz', 'cross_section_yz'], npz_dir_path='flslnk_npz', num_proc=1, \*\*kwargs)

#### prepare_view_visualizations(views=['isometric', 'cross_section_xy', 'cross_section_xz', 'cross_section_yz'], npz_dir_path='flslnk_npz', regenerate_mesh_x_y_z=False, \*\*kwargs)

Initialize view folders, unzip npz folder, and create mesh_x_y_z file.

#### view_visualization_cross_section(view, example, index)

Generates visualization of 2D cross section view.

#### view_visualization_isometric(view, example, index, \*\*kwargs)

## Module contents

### *class* flow3d.simulation.Simulation(version: float = 0, name: str = None, filename: str = 'simulation', use_adaptive_domain: bool = True, use_template: bool = True, verbose: bool = False, \*\*kwargs)

Bases: [`SimulationBase`](#flow3d.simulation.base.SimulationBase), [`SimulationHuggingFace`](#flow3d.simulation.huggingface.SimulationHuggingFace), [`SimulationMeasurements`](#flow3d.simulation.measurements.SimulationMeasurements), [`SimulationName`](#flow3d.simulation.name.SimulationName), [`SimulationParameters`](#flow3d.simulation.parameters.SimulationParameters), [`SimulationPostProcessing`](#flow3d.simulation.post_processing.SimulationPostProcessing), [`SimulationPrepin`](#flow3d.simulation.prepin.SimulationPrepin), [`SimulationRun`](#flow3d.simulation.run.SimulationRun), [`SimulationStatus`](#flow3d.simulation.status.SimulationStatus), `SimulationUtilsCompression`, `SimulationUtilsCrop`, `SimulationUtilsDecorators`, `SimulationUtilsMesh`, `SimulationUtilsMultiprocessing`, [`SimulationView`](#flow3d.simulation.view.SimulationView), [`SimulationVisualizations`](#flow3d.simulation.visualizations.SimulationVisualizations)
