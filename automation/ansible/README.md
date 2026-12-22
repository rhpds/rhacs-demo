# rhacs_demo.automation

Ansible collection used by the `agd_v2/rhacs-demo-cnv` catalog.

`ocp4_workload_rhacs_preview` runs after RHACS and OpenShift Lightspeed. It writes the RHACS 5.0 technology-preview environment variables onto the Central custom resource, and it grants Central access to Lightspeed so risk enrichment can call the in-cluster API.

`ocp4_workload_rhacs_olm_guard` runs before `ocp4_workload_rhacs`. OpenShift 5.0.1 has no `OLMConfig.spec.features.roleAggregation`, so RHACS operator 5.0.2 taints a new Central (`UnsafeRBAC`, RHSB-2026-022) and the workload times out. This role applies the KCS 7151037 admission policy and sets `IGNORE_UNSAFE_RBAC=true` on the operator subscription before Central is created. The same mitigation is in [core_workloads #215](https://github.com/rhpds/core_workloads/pull/215); this role is what the demo runs until that pull request is on the `core_workloads` revision the catalog clones.

`ocp4_workload_rhacs_vm_credentials` creates namespace `rhel-webserver` and Secret `rhacs-vm-satellite`. It does not create a VirtualMachine. `basic-setup/deploy-rhel-webserver.sh` reads that secret and creates the guest on a worker.
