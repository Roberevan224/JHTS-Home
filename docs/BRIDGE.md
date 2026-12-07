# Compatible local bridge

The v1.0 dashboard can check a bridge health endpoint. It does not include a bridge executable or vendor-specific device adapters.

Expected endpoints:
- GET /jhts/v1/health
- GET /jhts/v1/devices
- POST /jhts/v1/devices/{id}/commands

A production bridge must authenticate every request, pair/approve devices, allow-list commands, log privileged actions, and keep its management interface on a trusted network. Use an outbound authenticated relay for remote access; never expose the bridge port publicly.

Browser pages cannot reliably scan multicast networks or run persistently in the background. HTTPS pages may be blocked from calling plain HTTP LAN endpoints by browser mixed-content/CORS rules. Cloud Workers cannot directly reach private LAN addresses.