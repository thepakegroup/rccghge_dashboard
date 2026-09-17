# RCCGHGE Dashboard

Legacy RCCGHGE church administration surface. The immutable image
`rccghge-dashboard:ebbb0c356d90` is Live on OCI Flo. This admitted Fleet checkout is the only build source.

The former Vercel/template guidance is not production guidance. The guarded
RCCGHGE/HGE post-migration release controller is implemented; consult the Fleet manifesto and
`fleet-manifesto/evidence/2026-08-28/RCCGHGE-HGE-OCI-MIGRATION.md` before an
operational change.

## Local development

```bash
npm install
npm run dev
npm run lint
npm run build
```

Runtime configuration belongs in local ignored files or protected Fleet
secrets, never in the repository.
