# flow3d.workspace package

## Submodules

## flow3d.workspace.base module

### *class* flow3d.workspace.base.WorkspaceBase(name: str = None, filename: str = None, workspace_path=None, verbose=False, \*\*kwargs)

Bases: `object`

Workspace methods that do not rely on other classes.

#### create_workspace(portfolio_path)

Called by Portfolio manage.py
Creates folder to store data related to Flow3D workspace.

@param portfolio_dir: Portfolio directory

#### set_name(name=None, filename=None)

Sets the name and filename values of the class.

@param name: Name of workspace
@param filename: filename override of workspace (no spaces)

## flow3d.workspace.huggingface module

### *class* flow3d.workspace.huggingface.WorkspaceHuggingFace

Bases: `object`

Workspace Huggingface hub related api endpoint methods.

#### create_repo_and_add_collection_item(repo_id, collection_slug, repo_type='dataset', delete_existing=False, private=False)

Wrapper for creating repository and adding it to collection.

#### *static* upload_folder(repo_id, folder_path, path_in_repo, repo_type='dataset')

[https://huggingface.co/docs/huggingface_hub/en/package_reference/hf_api#huggingface_hub.HfApi.upload_folder](https://huggingface.co/docs/huggingface_hub/en/package_reference/hf_api#huggingface_hub.HfApi.upload_folder)

## flow3d.workspace.utils module

### *class* flow3d.workspace.utils.WorkspaceUtils

Bases: `object`

#### with_simulations()

Decorator for sorting and retrieving simulations within workspace.

## Module contents

### *class* flow3d.workspace.Workspace(name: str = None, filename: str = None, workspace_path: str = None, verbose=False, \*\*kwargs)

Bases: [`WorkspaceBase`](#flow3d.workspace.base.WorkspaceBase), `WorkspaceSimulationHuggingFace`, `WorkspaceSimulationMeasure`, `WorkspaceSimulationPost`, `WorkspaceSimulationPrepin`, `WorkspaceSimulationSimulate`, `WorkspaceSimulationView`, `WorkspaceSimulationVisualize`, [`WorkspaceUtils`](#flow3d.workspace.utils.WorkspaceUtils)
