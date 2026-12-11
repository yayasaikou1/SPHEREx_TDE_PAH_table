# SPHEREx 3.3 μm PAH emission in TDE hosts and matched controls

| Table | Rows | Contents |
|---|---:|---|
| [tde_hosts.csv](tde_hosts.csv) | 149 | Optically selected TDEs and host properties |
| [matched_controls.csv](matched_controls.csv) | 3,750 | Matched control galaxies |
| [tde_pah_epochs.csv](tde_pah_epochs.csv) | 191 | PAH measurements for 75 matched TDE hosts |
| [control_pah_epochs.csv](control_pah_epochs.csv) | 9,811 | PAH measurements for 3,750 controls |

## Identifiers and galaxy properties

| Column | Unit or type | Definition |
|---|---|---|
| `tde_id` | Identifier | TDE name shared by the two TDE tables |
| `tns_id` | Identifier | Transient Name Server record ID |
| `sdss_objid` | Identifier | SDSS DR7 photometric object ID shared by the two control tables (18 digits, read as text) |
| `ra_deg` | deg | ICRS right ascension of the transient or control galaxy |
| `dec_deg` | deg | ICRS declination of the transient or control galaxy |
| `z` | Dimensionless | Galaxy redshift |
| `log_mstar` | dex | Logarithmic stellar mass, log₁₀(M★/M☉) |
| `log_mstar_err_lo` | dex | Lower uncertainty on Stellar mass |
| `log_mstar_err_hi` | dex | Upper uncertainty on Stellar mass |
| `u_minus_r_rest` | AB mag | Rest-frame (u − r) color |
| `u_minus_r_rest_err_lo` | mag | Lower uncertainty on Color (`tde_hosts.csv` only) |
| `u_minus_r_rest_err_hi` | mag | Upper uncertainty on Color (`tde_hosts.csv` only) |
| `color_region` | Category | `blue` = blue cloud, `green` = green valley, `red` = red sequence |
| `in_matched_sample` | Flag | TDE host in the matched sample (1 = yes, 0 = no) |
| `n_detected_epochs` | Count | Number of epochs with a PAH detection |

## SPHEREx epoch measurements

| Column | Unit or type | Definition |
|---|---|---|
| `epoch_id` | Index | Original zero-based epoch number. Epochs without `S_complex` are omitted. |
| `mjd_start` | d | Observer-frame Modified Julian Date of the first observation |
| `mjd_end` | d | Observer-frame Modified Julian Date of the last observation |
| `S_complex` | Dimensionless | Detection score for the 3.3 μm PAH emission complex |
| `pah_detected` | Flag | 1 if `S_complex > 3`, 0 otherwise |
| `F_c` | erg s⁻¹ cm⁻² | Total integrated flux of the 3.3 μm PAH emission complex |
| `F_c_err_lo` | erg s⁻¹ cm⁻² | Lower uncertainty on `F_c` |
| `F_c_err_hi` | erg s⁻¹ cm⁻² | Upper uncertainty on `F_c` |
| `F_329` | erg s⁻¹ cm⁻² | Integrated flux of the 3.29 μm aromatic feature |
| `F_329_err_lo` | erg s⁻¹ cm⁻² | Lower uncertainty on `F_329` |
| `F_329_err_hi` | erg s⁻¹ cm⁻² | Upper uncertainty on `F_329` |
| `F_red` | erg s⁻¹ cm⁻² | Integrated red-wing flux (3.40 μm aliphatic feature and 3.47 μm plateau) |
| `F_red_err_lo` | erg s⁻¹ cm⁻² | Lower uncertainty on `F_red` |
| `F_red_err_hi` | erg s⁻¹ cm⁻² | Upper uncertainty on `F_red` |
