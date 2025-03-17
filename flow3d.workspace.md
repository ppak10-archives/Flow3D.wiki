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

## flow3d.workspace.utils module

### *class* flow3d.workspace.utils.WorkspaceUtils

Bases: `object`

#### with_simulations()

Decorator for sorting and retrieving simulations within workspace.

## Module contents
