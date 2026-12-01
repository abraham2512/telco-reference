.PHONY: check
check: compare_crs missing_crs check_sctp_kube_compare


.PHONY: compare_crs
compare_crs:
	@CLUSTER_COMPARE=$$(command -v kubectl-cluster_compare); \
	if [[ -z $${CLUSTER_COMPARE} ]]; then \
		echo "kubectl-cluster_compare tool isn't installed; please download it from https://github.com/openshift/kube-compare"; \
		exit 1; \
	fi; \
	$${CLUSTER_COMPARE} -r ./kube-compare-reference/metadata.yaml -f ./reference-crs,./hack/cluster-default-crs -R -p ./kube-compare-reference/comparison-overrides.yaml


.PHONY: missing_crs
missing_crs:
	./compare.sh reference-crs kube-compare-reference kube-compare-reference/compare_ignore

.PHONY: check_sctp_kube_compare
check_sctp_kube_compare:
	diff -u ../install/clusterinstance/extra-manifests/sctp_module_mc.yaml kube-compare-reference/optional/other/sctp_module_mc.yaml
