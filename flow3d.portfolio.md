# flow3d.portfolio package

## Submodules

## flow3d.portfolio.base module

### *class* flow3d.portfolio.base.PortfolioBase(portfolio_path='out', verbose=False, \*\*kwargs)

Bases: `object`

Main portfolio methods that do not rely on other classes.

#### create_portfolio_directory(portfolio_path)

Creates portfolio output directory for workspaces.

@param portfolio_path: path to portfolio directory

## flow3d.portfolio.workspace module

### *class* flow3d.portfolio.workspace.PortfolioWorkspace

Bases: `object`

Portfolio class for Workspace methods

#### create_workspace(name=None, portfolio_path=None, \*\*kwargs)

Creates folder to store data related to Flow3D workspace.

@param name: Name of workspace
@param portfolio_path: Override of portfolio path

## Module contents

### *class* flow3d.portfolio.Portfolio(portfolio_path='out', verbose=False, \*\*kwargs)

Bases: [`PortfolioBase`](#flow3d.portfolio.base.PortfolioBase), [`PortfolioWorkspace`](#flow3d.portfolio.workspace.PortfolioWorkspace)
