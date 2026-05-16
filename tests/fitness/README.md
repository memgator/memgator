# Fitness Functions
Guardianes arquitectónicos que corren en CI.
- contract-compliance: cambios en /core/ no rompen /specs/contracts/
- isolation-check: no hay imports directos entre /core/ y /adapters/
- policy-coverage: todo path de memoria pasa por interceptor AGT
- spec-traceability: cada REQ-XXX tiene test asociado
