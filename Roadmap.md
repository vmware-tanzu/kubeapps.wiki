This serves as a high-level roadmap for the Kubeapps project. The [milestone labels](https://github.com/kubeapps/kubeapps/labels?utf8=%E2%9C%93&q=milestone%2F+) are the definitive source of information for the roadmap.

# 1.x Roadmap

## 1.0.0 ([released](https://github.com/kubeapps/kubeapps/releases/tag/v1.0.0))

- Improved/aligned nomenclature in the project (e.g. Charts page renamed to Catalog)
- Redesign of the Service Catalog Instance page
- Removal of Service Binding pane from App Deploy/Upgrade forms
- Lower role-based access control requirements to just namespaced Roles/RoleBindings (removes ClusterRoles/Bindings)

## 1.1.0 ([released](https://github.com/kubeapps/kubeapps/releases/tag/v1.1.0))
- Read an app's Secrets from the Application's page
- Kubeapps itself can be upgraded like any other app

## 1.2.0 ([released](https://github.com/kubeapps/kubeapps/releases/tag/v1.2.0))
- Discover updates for installed apps
- Improves responsiveness of Application pages

## 1.3.0 ([released](https://github.com/kubeapps/kubeapps/releases/tag/v1.3.0))
- Auth: OIDC Support

## Planned Features

- Improved app deployment status
  - Support for workloads other than Deployments
- e2e browser automation test suite
- Explore other authN/authZ options
  - User/Pass support?
- App Repository visibility (last updated, errors updating, logs)
- UX/UI overhaul
- Improve app deployment and upgrade experience
  - Simpler values input, support for overlays, templates
  - Form-based values input using [JSON Schema from charts](https://github.com/helm/community/blob/master/helm-v3/001-charts.md#schematized-values-files)
- App rollback and version history
- Idea: more detailed statuses of Kubernetes Workloads
  - Retrieve Pod logs
  - Traffic/monitoring metrics
- Rethink Service Catalog Workflow with Apps
  - Merge Service and App Catalogs
- App deployment progress bar