This serves as a high-level roadmap for the Kubeapps project. The [milestone labels](https://github.com/kubeapps/kubeapps/labels?utf8=%E2%9C%93&q=milestone%2F+) are the definitive source of information for the roadmap.

# 1.x Roadmap

## 1.0.0 ([released](https://github.com/kubeapps/kubeapps/releases/tag/v1.0.0))

- Improved/aligned nomenclature in the project (e.g. Charts page renamed to Catalog)
- Redesign of the Service Catalog Instance page
- Removal of Service Binding pane from App Deploy/Upgrade forms
- Lower role-based access control requirements to just namespaced Roles/RoleBindings (removes ClusterRoles/Bindings)

## 1.1.0 (Not Finalized)

- Improved app deployment status
  - Support for workloads other than Deployments
- e2e browser automation test suite
- General refactoring and consistency improvements
- Auth: OIDC Support

## 1.2.0 (Not Finalized)

- App Repository visibility (last updated, errors updating, logs)
- UX/UI overhaul
- Improve app deployment and upgrade experience
  - Simpler values input, support for overlays, templates
- App rollback and version history
- Idea: more detailed statuses of Kubernetes Workloads
  - Retrieve Pod logs
  - Traffic/monitoring metrics
- Rethink Service Catalog Workflow with Apps
  - Merge Service and App Catalogs
- App deployment progress bar
- Discover updates for installed apps
- Explore other authN/authZ options
  - User/Pass support?