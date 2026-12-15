# soul

Mono-repo for SOUL (Saving Oriented Universal Lottery). Each part of the project lives in its own repository, pulled in here as a git submodule.

## Status

SOUL is not ready for testnet or mainnet launch. See [`docs/MVP_READINESS.md`](docs/MVP_READINESS.md) for the readiness assessment. The 20 Nov 2026 security audit of `be-contracts` is a no-go until its critical and high findings (be-contracts #22 to #26) are fixed. Open work is tracked as issues in each repository.

## documents

This repo is the home of all the design, UML and brain-storming documents.

## fe-platform

- Frontend Platform repository where the UI is hosted.
- Built with React + Vite (TypeScript), Tailwind CSS and wagmi/viem.
- Deployed on `vercel`.

## be-contracts

- Backend Contracts repository to host all the solidity contracts.
- Built using `foundry`, `chainlink functions`, `chainlink automation`, `chainlink CCIP` and `chainlink VRF` (migration from VRF v2 to v2.5 is tracked in be-contracts #25).
- Deployed on `avalanche fuji testnet`.

## be-analytics-api

- Backend analytics api repository to host the city index API which feeds on the parcl.io api.
- Build using `nodejs` and `express`
- Deployed on `google cloud run`
