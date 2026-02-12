# Curve ETH/stETH Info Pack (Public)

This repository contains a docs/data-only dossier for the Curve ETH/stETH pool on Ethereum, with no scanning scripts included.

## Target

- Pool: 0xDC24316b9AE028F1497c275EB9192a3Ea0f67022
- LP token: 0x06325440D014e39736583c165C2963BA99fAf14E
- Gauge: 0x182b723a58739a9c974cfdb385ceadb237453c28

## Included

- Verified source code + ABIs for pool/LP/gauge in `contracts/`
- Address and reference docs in `docs/CONTRACT_ADDRESSES.md`
- On-chain snapshot report in `docs/FULL_INFO.md`
- Machine-readable full data in `data/FULL_INFO.json`

## Notes

- Snapshot data is point-in-time and block-specific.
- TVL uses on-chain balances + ETH/USD Chainlink pricing, assuming stETH ≈ ETH.
