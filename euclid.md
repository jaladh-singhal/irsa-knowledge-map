# Euclid at IRSA

> Where Euclid data lives at the NASA/IPAC Infrared Science Archive (IRSA) and how to query it: release status, and each dataset's query names, paths, DOIs and tutorials. Generated from the [IRSA knowledge map](https://github.com/jaladh-singhal/irsa-knowledge-map) on 2026-12-12; its names and links are checked against IRSA's live services weekly. A name missing here is not confirmed, not proof it doesn't exist: check `Irsa.list_collections()` and `Irsa.list_catalogs()` in astroquery before concluding.

Euclid: ESA (NASA partner), launched 2023-07-01. IRSA's mission page: <https://irsa.ipac.caltech.edu/Missions/euclid.html>.

## IRSA services

Datasets below list how to reach them as `<service key> <name>`, e.g. `sia euclid_DpdMerBksMosaic`.

- `sia`: Simple Image Access v2 (`https://irsa.ipac.caltech.edu/SIA?COLLECTION={name}`; Python: astroquery Irsa.query_sia(collection=...); docs <https://irsa.ipac.caltech.edu/ibe/sia.html>)
- `ssa`: Simple Spectral Access (`https://irsa.ipac.caltech.edu/SSA?COLLECTION={name}`; Python: astroquery Irsa.query_ssa(collection=...); docs <https://irsa.ipac.caltech.edu/ibe/ssa.html>)
- `tap`: Table Access Protocol (`https://irsa.ipac.caltech.edu/TAP`; Python: astroquery Irsa.query_tap(...) or pyvo; docs <https://irsa.ipac.caltech.edu/docs/program_interface/TAP.html>)
- `scs`: Simple Cone Search (`https://irsa.ipac.caltech.edu/SCS?table={name}`; docs <https://irsa.ipac.caltech.edu/docs/vo_scs.html>)
- `cutout`: IBE cutouts (append ?center=RA,DEC&size=DEG to an on-prem file URL; docs <https://irsa.ipac.caltech.edu/ibe/cutouts.html>)
- `browse`: Browsable directories (docs <https://irsa.ipac.caltech.edu/ibe/>)
- `s3`: AWS S3 (Open Data) (docs <https://irsa.ipac.caltech.edu/cloud_access/>)
- `s3_browser`: S3 bucket browser (docs <https://irsa.ipac.caltech.edu/cloud_access/>)
- `hats`: HATS Parquet (docs <https://irsa.ipac.caltech.edu/docs/parquet_catalogs/>)
- `gui`: Mission Data Explorer / IRSA Viewer
- `script`: Bulk download scripts (wget/curl)
- `moc`: MOC coverage maps (Python: mocpy MOC.from_fits(url); docs <https://irsa.ipac.caltech.edu/data/MOC/>)

## Releases

| Release | Id | Kind | Status | Released | Overview |
| --- | --- | --- | --- | --- | --- |
| Early Release Observations | `euclid.ero` | release | available | 2024-05-23 | <https://irsa.ipac.caltech.edu/data/Euclid/docs/overview_ero.html> |
| Quick Release 1 | `euclid.q1` | release | available | 2025-03-19 | <https://irsa.ipac.caltech.edu/data/Euclid/docs/overview_q1.html> |
| Quick Release 2 | `euclid.q2` | release | available | 2026-06-24 | <https://irsa.ipac.caltech.edu/data/Euclid/docs/overview_q2.html> |
| Data Release 1 | `euclid.dr1` | release | available | 2026-11-12 | <https://irsa.ipac.caltech.edu/data/Euclid/docs/overview_dr1.html> |

## Early Release Observations (`euclid.ero`, available)

- Predates Q1 and is a separate set of targeted observations; superseded by Q1 and later releases
- **ERO image stacks** (`euclid.ero.stacks`, image): sia `euclid_ero`; browse <https://irsa.ipac.caltech.edu/data/Euclid/ERO/images/>; gui `euclid_ero`; moc <https://irsa.ipac.caltech.edu/data/MOC/euclid_ero.moc.fits>; files `{target}/Euclid-{VIS|NISP}-Stack-ERO-{target}.DR3.tar`
- **ERO source catalogues** (`euclid.ero.stack-catalogs`, catalog): browse <https://irsa.ipac.caltech.edu/data/Euclid/ERO/images/>; files `{target}/Euclid-{VIS|NISP}-Catalog-ERO-{target}.DR3.tar.gz`

## Quick Release 1 (`euclid.q1`, available)

- Fields: EDF-N, EDF-F, EDF-S, LDN1641 (LDN1641 has no EXT data)
- MD5 checksums are under checksums/ in the on-prem root
- Bulk download scripts are in the S3 bucket under q1/
- Release roots: browse <https://irsa.ipac.caltech.edu/ibe/data/euclid/q1/>; s3 `s3://nasa-irsa-euclid-q1/q1/`; s3_browser <https://nasa-irsa-euclid-q1.s3.us-east-1.amazonaws.com/index.html>
- **MER multiwavelength mosaics** (`euclid.q1.mer-mosaic`, image): sia `euclid_DpdMerBksMosaic`; cutout; browse <https://irsa.ipac.caltech.edu/ibe/data/euclid/q1/MER/>; s3 `s3://nasa-irsa-euclid-q1/q1/MER/`; gui `Euclid Data Explorer`; moc <https://irsa.ipac.caltech.edu/data/MOC/euclid_q1_coverage.moc.fits>; DOI [10.26131/IRSA601](https://doi.org/10.26131/IRSA601); files `MER/{tile}/{instrument_dir}/EUC_MER_BGSUB-MOSAIC-{filter}_TILE{tile}-*_{timestamp}_*.fits`
- **MER segmentation maps** (`euclid.q1.mer-segmentation`, image): browse <https://irsa.ipac.caltech.edu/ibe/data/euclid/q1/MER_SEG/>; s3 `s3://nasa-irsa-euclid-q1/q1/MER_SEG/`; files `MER_SEG/{tile}/EUC_MER_FINAL-SEGMAP_TILE{tile}-*_{timestamp}_*.fits`
- **VIS calibrated quadrant frames** (`euclid.q1.vis-frames`, image): sia `euclid_DpdVisCalibratedQuadFrame`; browse <https://irsa.ipac.caltech.edu/ibe/data/euclid/q1/VIS/>; s3 `s3://nasa-irsa-euclid-q1/q1/VIS/`; DOI [10.26131/IRSA599](https://doi.org/10.26131/IRSA599); files `VIS/{obs_id}/EUC_VIS_*.fits`
- **NISP calibrated frames** (`euclid.q1.nir-frames`, image): sia `euclid_DpdNirCalibratedFrame`; browse <https://irsa.ipac.caltech.edu/ibe/data/euclid/q1/NIR/>; s3 `s3://nasa-irsa-euclid-q1/q1/NIR/`; DOI [10.26131/IRSA600](https://doi.org/10.26131/IRSA600); files `NIR/{obs_id}/EUC_NIR_*.fits`
- **Raw VIS and NISP frames** (`euclid.q1.raw-frames`, image): browse <https://irsa.ipac.caltech.edu/ibe/data/euclid/q1/RAW/>; s3 `s3://nasa-irsa-euclid-q1/q1/RAW/`; DOI [10.26131/IRSA614](https://doi.org/10.26131/IRSA614); files `RAW/{obs_id}/EUC_LE1_{VIS|NISP}-{obs_id_padded}-1-D_{timestamp}*.fits`
- **VMPZ HEALPix masks and maps** (`euclid.q1.vmpz`, image): browse <https://irsa.ipac.caltech.edu/ibe/data/euclid/q1/VMPZ/>; s3 `s3://nasa-irsa-euclid-q1/q1/VMPZ/`; DOI [10.26131/IRSA617](https://doi.org/10.26131/IRSA617); files `VMPZ/VMPZ_HEALPIX_{BIT_MASK|FOOTPRINT_MASK|COVERAGE_MASK|DEPTH_MAP|INFO_MAP}/{tile}/EUC_LE3_VMPZ-ID_*-{tile}_{timestamp}_*.fits`
- **SIR 1D combined spectra** (`euclid.q1.sir-spectra`, spectrum): ssa `euclid_DpdSirCombinedSpectra`; browse <https://irsa.ipac.caltech.edu/ibe/data/euclid/q1/SIR/>; s3 `s3://nasa-irsa-euclid-q1/q1/SIR/`; DOI [10.26131/IRSA616](https://doi.org/10.26131/IRSA616); files `SIR/{tile}/EUC_SIR_W-COMBSPEC_{tile}_{timestamp}.fits`
- **SIR calibrated 2D science frames** (`euclid.q1.sir-frames`, image): browse <https://irsa.ipac.caltech.edu/ibe/data/euclid/q1/SIR/>; s3 `s3://nasa-irsa-euclid-q1/q1/SIR/`; DOI [10.26131/IRSA615](https://doi.org/10.26131/IRSA615); files `SIR/{obs_id}/EUC_SIR_W-SCIFRM_BKGSUB_{obs_id}_*.fits`
- **MER final catalog** (`euclid.q1.mer-catalog`, catalog): tap `euclid_q1_mer_catalogue`; scs `euclid_q1_mer_catalogue`; gui `Euclid Data Explorer`; moc <https://irsa.ipac.caltech.edu/data/MOC/euclid_q1_mer_catalogue.moc.fits>; DOI [10.26131/IRSA602](https://doi.org/10.26131/IRSA602)
- **MER morphology catalog** (`euclid.q1.mer-morphology`, catalog): tap `euclid_q1_mer_morphology`; DOI [10.26131/IRSA603](https://doi.org/10.26131/IRSA603)
- **MER cutouts catalog** (`euclid.q1.mer-cutouts`, catalog): tap `euclid_q1_mer_cutouts`; DOI [10.26131/IRSA619](https://doi.org/10.26131/IRSA619)
- **PHZ photo-z catalog** (`euclid.q1.phz-photo-z`, catalog): tap `euclid_q1_phz_photo_z`; DOI [10.26131/IRSA604](https://doi.org/10.26131/IRSA604)
- **PHZ classification catalog** (`euclid.q1.phz-classification`, catalog): tap `euclid_q1_phz_classification`; DOI [10.26131/IRSA622](https://doi.org/10.26131/IRSA622)
- **PHZ galaxy SED catalog** (`euclid.q1.phz-galaxy-sed`, catalog): tap `euclid_q1_phz_galaxy_sed`; DOI [10.26131/IRSA621](https://doi.org/10.26131/IRSA621)
- **PHZ star SED catalog** (`euclid.q1.phz-star-sed`, catalog): tap `euclid_q1_phz_star_sed`; DOI [10.26131/IRSA620](https://doi.org/10.26131/IRSA620)
- **PHZ star template catalog** (`euclid.q1.phz-star-template`, catalog): tap `euclid_q1_phz_star_template`; DOI [10.26131/IRSA625](https://doi.org/10.26131/IRSA625)
- **PHZ NIR physical parameters catalog** (`euclid.q1.phz-nir-physical-parameters`, catalog): tap `euclid_q1_phz_nir_physical_parameters`; DOI [10.26131/IRSA624](https://doi.org/10.26131/IRSA624)
- **PHZ QSO physical parameters catalog** (`euclid.q1.phz-qso-physical-parameters`, catalog): tap `euclid_q1_phz_qso_physical_parameters`; DOI [10.26131/IRSA623](https://doi.org/10.26131/IRSA623)
- **SPE redshift catalog - galaxy candidates** (`euclid.q1.spe-galaxy-candidates`, catalog): tap `euclid_q1_spectro_zcatalog_spe_galaxy_candidates`; DOI [10.26131/IRSA607](https://doi.org/10.26131/IRSA607)
- **SPE redshift catalog - QSO candidates** (`euclid.q1.spe-qso-candidates`, catalog): tap `euclid_q1_spectro_zcatalog_spe_qso_candidates`; DOI [10.26131/IRSA608](https://doi.org/10.26131/IRSA608)
- **SPE redshift catalog - star candidates** (`euclid.q1.spe-star-candidates`, catalog): tap `euclid_q1_spectro_zcatalog_spe_star_candidates`; DOI [10.26131/IRSA609](https://doi.org/10.26131/IRSA609)
- **SPE redshift catalog - classification** (`euclid.q1.spe-classification`, catalog): tap `euclid_q1_spectro_zcatalog_spe_classification`; DOI [10.26131/IRSA606](https://doi.org/10.26131/IRSA606)
- **SPE redshift catalog - quality** (`euclid.q1.spe-quality`, catalog): tap `euclid_q1_spectro_zcatalog_spe_quality`; DOI [10.26131/IRSA605](https://doi.org/10.26131/IRSA605)
- **SPE lines catalog - spectral lines** (`euclid.q1.spe-line-features`, catalog): tap `euclid_q1_spe_lines_line_features`; DOI [10.26131/IRSA610](https://doi.org/10.26131/IRSA610)
- **SPE lines catalog - continuum features** (`euclid.q1.spe-continuum-features`, catalog): tap `euclid_q1_spe_lines_continuum_features`; DOI [10.26131/IRSA611](https://doi.org/10.26131/IRSA611)
- **SPE lines catalog - atomic indices** (`euclid.q1.spe-atomic-indices`, catalog): tap `euclid_q1_spe_lines_atomic_indices`; DOI [10.26131/IRSA612](https://doi.org/10.26131/IRSA612)
- **SPE lines catalog - molecular indices** (`euclid.q1.spe-molecular-indices`, catalog): tap `euclid_q1_spe_lines_molecular_indices`; DOI [10.26131/IRSA613](https://doi.org/10.26131/IRSA613)
- **SPE models catalog - lines** (`euclid.q1.spe-lines-models`, catalog): tap `euclid_q1_spectro_model_catalog_spe_lines_catalog`; DOI [10.26131/IRSA626](https://doi.org/10.26131/IRSA626)
- **SPE star models catalog** (`euclid.q1.spe-star-models`, catalog): tap `euclid_q1_spectro_model_catalog_spe_star_models`; DOI [10.26131/IRSA627](https://doi.org/10.26131/IRSA627)
- **MER catalog FITS files** (`euclid.q1.mer-catalog-files`, catalog): browse <https://irsa.ipac.caltech.edu/ibe/data/euclid/q1/catalogs/MER_FINAL_CATALOG/>; s3 `s3://nasa-irsa-euclid-q1/q1/catalogs/MER_FINAL_CATALOG/`; files `catalogs/MER_FINAL_CATALOG/{tile}/EUC_MER_FINAL-{CAT|CUTOUTS-CAT|MORPH-CAT}_TILE{tile}-*_{timestamp}_*.fits`
- **PHZ catalog FITS files** (`euclid.q1.phz-catalog-files`, catalog): browse <https://irsa.ipac.caltech.edu/ibe/data/euclid/q1/catalogs/PHZ_PF_OUTPUT_CATALOG/>; s3 `s3://nasa-irsa-euclid-q1/q1/catalogs/PHZ_PF_OUTPUT_CATALOG/`; browse <https://irsa.ipac.caltech.edu/ibe/data/euclid/q1/catalogs/PHZ_PF_OUTPUT_FOR_L3/>; s3 `s3://nasa-irsa-euclid-q1/q1/catalogs/PHZ_PF_OUTPUT_FOR_L3/`; files `catalogs/{PHZ_PF_OUTPUT_CATALOG|PHZ_PF_OUTPUT_FOR_L3}/{tile}/EUC_PHZ_*_{timestamp}_*.fits`
- **SPE catalog FITS files** (`euclid.q1.spe-catalog-files`, catalog): browse <https://irsa.ipac.caltech.edu/ibe/data/euclid/q1/catalogs/SPE_PF_OUTPUT_CATALOG/>; s3 `s3://nasa-irsa-euclid-q1/q1/catalogs/SPE_PF_OUTPUT_CATALOG/`; files `catalogs/SPE_PF_OUTPUT_CATALOG/{tile}/EUC_SPE_WIDE-CAT-*-{tile}_*_{timestamp}_*.fits`
- **VIS calibrated-frame catalogs** (`euclid.q1.vis-frame-catalog`, catalog): browse <https://irsa.ipac.caltech.edu/ibe/data/euclid/q1/catalogs/VIS_CAL_CATALOG/>; s3 `s3://nasa-irsa-euclid-q1/q1/catalogs/VIS_CAL_CATALOG/`; files `catalogs/VIS_CAL_CATALOG/{obs_id}/EUC_VIS_SWL-CAT-*.fits`
- **NISP calibrated-frame catalogs** (`euclid.q1.nir-frame-catalog`, catalog): browse <https://irsa.ipac.caltech.edu/ibe/data/euclid/q1/catalogs/NIR_CAL_CATALOG/>; s3 `s3://nasa-irsa-euclid-q1/q1/catalogs/NIR_CAL_CATALOG/`; files `catalogs/NIR_CAL_CATALOG/{obs_id}/EUC_NIR_W-CALIB-CAT_*.fits`
- **TILE ID to Observation ID association table** (`euclid.q1.tileid-association`, table): tap `euclid.tileid_association_q1`
- **Object ID to spectral file association table** (`euclid.q1.objectid-spectrafile-association`, table): tap `euclid.objectid_spectrafile_association_q1`
- **CAOM observation table** (`euclid.q1.caom-observation`, table): tap `euclid.observation_euclid_q1`
- **CAOM plane table** (`euclid.q1.caom-plane`, table): tap `euclid.plane_euclid_q1`
- **CAOM artifact table** (`euclid.q1.caom-artifact`, table): tap `euclid.artifact_euclid_q1`
- **Merged objects (HATS)** (`euclid.q1.merged-objects`, catalog): hats `s3://nasa-irsa-euclid-q1/contributed/q1/merged_objects/hats`; browse <https://irsa.ipac.caltech.edu/data/download/parquet/euclid/q1/merged_objects/hats/>

## Quick Release 2 (`euclid.q2`, available)

- VIS imaging only; no TAP catalogs or S3
- Uses the DR10 data model
- Calibration catalogues are not for statistics
- SHA-256 checksums: https://irsa.ipac.caltech.edu/data/Euclid/q2/checksums.sha256
- **VIS quadrant frames** (`euclid.q2.vis-frames`, image): sia `euclid_q2`; browse <https://irsa.ipac.caltech.edu/data/Euclid/q2/data/>; gui `euclid_q2`; moc <https://irsa.ipac.caltech.edu/data/MOC/euclid_q2.moc.fits>; files `EUC_VIS_SWL-{DET|BKG|WGT|CAT}-{obs_id}-{dither}-{expnum}__*.fits`
- **PSFEx PSF model** (`euclid.q2.psfex-model`, calibration): browse <https://irsa.ipac.caltech.edu/data/Euclid/q2/PSFEx_model/>
- **Calibration catalogues** (`euclid.q2.calibration-catalogues`, catalog): browse <https://irsa.ipac.caltech.edu/data/Euclid/q2/calibration_catalogues/>

## Data Release 1 (`euclid.dr1`, available)

- This is DR1-Foundation, most of the DR1 products; the complete DR1, expected mid-2027, adds higher-level science products
- Cloud only: no on-prem browse folder
- No SSA for DR1 spectra yet; find a spectrum's file with euclid.objectid_spectrafile_association_dr1 (SIR 1D Spectra tutorial)
- Release roots: s3 `s3://nasa-irsa-euclid-dr1/dr1/`; hats `s3://nasa-irsa-euclid-dr1/contributed/dr1/hats/`; s3_browser <https://nasa-irsa-euclid-dr1.s3.us-east-1.amazonaws.com/index.html>
- **MER multiwavelength mosaics** (`euclid.dr1.mer-mosaic`, image): sia `euclid_dr1_wide_DpdMerBksMosaic`; sia `euclid_dr1_deep_DpdMerBksMosaic`; s3 `s3://nasa-irsa-euclid-dr1/dr1/MER/`; moc <https://irsa.ipac.caltech.edu/data/MOC/euclid_dr1_wide.moc.moc.fits>; moc <https://irsa.ipac.caltech.edu/data/MOC/euclid_dr1_deep.moc.moc.fits>; DOI [10.26131/IRSA683](https://doi.org/10.26131/IRSA683); files `MER/{tile}/{instrument_dir}/EUC_MER_BGSUB-MOSAIC-{filter}_TILE{tile}-*_{timestamp}_*.fits`
- **MER segmentation maps** (`euclid.dr1.mer-segmentation`, image): s3 `s3://nasa-irsa-euclid-dr1/dr1/MER_SEG/`
- **VIS stacked frames** (`euclid.dr1.vis-stacks`, image): sia `euclid_dr1_DpdVisStackedFrame`; s3 `s3://nasa-irsa-euclid-dr1/dr1/VIS/`; DOI [10.26131/IRSA681](https://doi.org/10.26131/IRSA681); files `VIS/{obs_id}/EUC_VIS_SWL-{STK|WGT|PSF}-*.fits`
- **NISP stacked frames** (`euclid.dr1.nir-stacks`, image): sia `euclid_dr1_DpdNirStackedFrame`; s3 `s3://nasa-irsa-euclid-dr1/dr1/NIR/`; DOI [10.26131/IRSA682](https://doi.org/10.26131/IRSA682)
- **VIS calibrated quadrant frames** (`euclid.dr1.vis-frames`, image): s3 `s3://nasa-irsa-euclid-dr1/dr1/VIS_QUAD/`
- **NISP calibrated frames** (`euclid.dr1.nir-frames`, image): s3 `s3://nasa-irsa-euclid-dr1/dr1/NIR/`
- **Raw VIS and NISP frames** (`euclid.dr1.raw-frames`, image): s3 `s3://nasa-irsa-euclid-dr1/dr1/RAW/`
- **VMPZ HEALPix masks and maps** (`euclid.dr1.vmpz`, image): s3 `s3://nasa-irsa-euclid-dr1/dr1/VMPZ_HEALPIX_BIT_MASK/`; s3 `s3://nasa-irsa-euclid-dr1/dr1/VMPZ_HEALPIX_COVERAGE_MASK/`; s3 `s3://nasa-irsa-euclid-dr1/dr1/VMPZ_HEALPIX_DEPTH_MAP/`; s3 `s3://nasa-irsa-euclid-dr1/dr1/VMPZ_HEALPIX_FOOTPRINT_MASK/`; s3 `s3://nasa-irsa-euclid-dr1/dr1/VMPZ_HEALPIX_INFO_MAP/`; s3 `s3://nasa-irsa-euclid-dr1/dr1/VMPZ_EFFECTIVE_COVERAGE/`; s3 `s3://nasa-irsa-euclid-dr1/dr1/NIRPRMS_VMPZ_HEALPIX_INFO_MAP/`
- **SIR 1D combined spectra** (`euclid.dr1.sir-spectra`, spectrum): s3 `s3://nasa-irsa-euclid-dr1/dr1/SIR_COMBINED_SPECTRA/`; hats `s3://nasa-irsa-euclid-dr1/contributed/dr1/hats/reformatted_catalogs/sir_combined_spectra`; DOI [10.26131/IRSA680](https://doi.org/10.26131/IRSA680); files `SIR_COMBINED_SPECTRA/{tile}/EUC_SIR_W-COMBSPEC_{tile}_{timestamp}.fits`
- **SIR calibrated 2D science frames** (`euclid.dr1.sir-frames`, image): s3 `s3://nasa-irsa-euclid-dr1/dr1/SIR_SCIENCE_FRAME/`
- **MER final catalog** (`euclid.dr1.mer-catalog`, catalog): tap `euclid_dr1_mer_catalogue_wide_survey` [wide_survey] (DOI [10.26131/IRSA673](https://doi.org/10.26131/IRSA673)); tap `euclid_dr1_mer_catalogue_deep_survey` [deep_survey] (DOI [10.26131/IRSA675](https://doi.org/10.26131/IRSA675)); tap `euclid_dr1_mer_catalogue_deep_mode` [deep_mode] (DOI [10.26131/IRSA676](https://doi.org/10.26131/IRSA676)); tap `euclid_dr1_mer_catalogue_wide_mode` [wide_mode] (DOI [10.26131/IRSA674](https://doi.org/10.26131/IRSA674)); hats `s3://nasa-irsa-euclid-dr1/contributed/dr1/hats/reformatted_catalogs/mer_catalogue_wide_survey` [wide_survey]; hats `s3://nasa-irsa-euclid-dr1/contributed/dr1/hats/reformatted_catalogs/mer_catalogue_deep_survey` [deep_survey]; hats `s3://nasa-irsa-euclid-dr1/contributed/dr1/hats/reformatted_catalogs/mer_catalogue_deep_mode` [deep_mode]; hats `s3://nasa-irsa-euclid-dr1/contributed/dr1/hats/reformatted_catalogs/mer_catalogue_wide_mode` [wide_mode]; hats `s3://nasa-irsa-euclid-dr1/contributed/dr1/hats/reformatted_catalogs/mer_catalogue_deep_visits` [deep_visits] (DOI [10.26131/IRSA677](https://doi.org/10.26131/IRSA677)); moc <https://irsa.ipac.caltech.edu/data/MOC/euclid_dr1_mer_catalogue_wide_survey.moc.fits> [wide_survey]; moc <https://irsa.ipac.caltech.edu/data/MOC/euclid_dr1_mer_catalogue_deep_survey.moc.fits> [deep_survey]; moc <https://irsa.ipac.caltech.edu/data/MOC/euclid_dr1_mer_catalogue_deep_mode.moc.fits> [deep_mode]; moc <https://irsa.ipac.caltech.edu/data/MOC/euclid_dr1_mer_catalogue_wide_mode.moc.fits> [wide_mode]
- **MER catalog - extra-band photometry (deep tiles)** (`euclid.dr1.mer-catalog-photometry`, catalog): tap `euclid_dr1_mer_catalogue_deep_survey_photometry` [deep_survey]; tap `euclid_dr1_mer_catalogue_deep_mode_photometry` [deep_mode]; hats `s3://nasa-irsa-euclid-dr1/contributed/dr1/hats/reformatted_catalogs/mer_catalogue_deep_survey_photometry` [deep_survey]; hats `s3://nasa-irsa-euclid-dr1/contributed/dr1/hats/reformatted_catalogs/mer_catalogue_deep_mode_photometry` [deep_mode]
- **MER morphology catalog** (`euclid.dr1.mer-morphology`, catalog): hats `s3://nasa-irsa-euclid-dr1/contributed/dr1/hats/reformatted_catalogs/mer_morphology_wide_survey` [wide_survey]; hats `s3://nasa-irsa-euclid-dr1/contributed/dr1/hats/reformatted_catalogs/mer_morphology_deep_survey` [deep_survey]; hats `s3://nasa-irsa-euclid-dr1/contributed/dr1/hats/reformatted_catalogs/mer_morphology_deep_mode` [deep_mode]; hats `s3://nasa-irsa-euclid-dr1/contributed/dr1/hats/reformatted_catalogs/mer_morphology_wide_mode` [wide_mode]; hats `s3://nasa-irsa-euclid-dr1/contributed/dr1/hats/reformatted_catalogs/mer_morphology_deep_visits` [deep_visits]
- **MER cutouts catalog** (`euclid.dr1.mer-cutouts`, catalog): hats `s3://nasa-irsa-euclid-dr1/contributed/dr1/hats/reformatted_catalogs/mer_cutouts_wide_survey` [wide_survey]; hats `s3://nasa-irsa-euclid-dr1/contributed/dr1/hats/reformatted_catalogs/mer_cutouts_deep_survey` [deep_survey]; hats `s3://nasa-irsa-euclid-dr1/contributed/dr1/hats/reformatted_catalogs/mer_cutouts_deep_mode` [deep_mode]; hats `s3://nasa-irsa-euclid-dr1/contributed/dr1/hats/reformatted_catalogs/mer_cutouts_wide_mode` [wide_mode]; hats `s3://nasa-irsa-euclid-dr1/contributed/dr1/hats/reformatted_catalogs/mer_cutouts_deep_visits` [deep_visits]
- **PHZ photo-z catalog** (`euclid.dr1.phz-photo-z`, catalog): tap `euclid_dr1_phz_photo_z_wide` [wide] (DOI [10.26131/IRSA689](https://doi.org/10.26131/IRSA689)); tap `euclid_dr1_phz_photo_z_deep_survey` [deep_survey] (DOI [10.26131/IRSA690](https://doi.org/10.26131/IRSA690)); hats `s3://nasa-irsa-euclid-dr1/contributed/dr1/hats/reformatted_catalogs/phz_photo_z_wide` [wide]; hats `s3://nasa-irsa-euclid-dr1/contributed/dr1/hats/reformatted_catalogs/phz_photo_z_deep_survey` [deep_survey]; hats `s3://nasa-irsa-euclid-dr1/contributed/dr1/hats/reformatted_catalogs/phz_photo_z_deep_mode` [deep_mode]; hats `s3://nasa-irsa-euclid-dr1/contributed/dr1/hats/reformatted_catalogs/phz_photo_z_deep_visits` [deep_visits]
- **PHZ classification catalog** (`euclid.dr1.phz-classification`, catalog): tap `euclid_dr1_phz_classification_wide` [wide] (DOI [10.26131/IRSA687](https://doi.org/10.26131/IRSA687)); tap `euclid_dr1_phz_classification_deep_survey` [deep_survey] (DOI [10.26131/IRSA688](https://doi.org/10.26131/IRSA688)); hats `s3://nasa-irsa-euclid-dr1/contributed/dr1/hats/reformatted_catalogs/phz_classification_wide` [wide]; hats `s3://nasa-irsa-euclid-dr1/contributed/dr1/hats/reformatted_catalogs/phz_classification_deep_survey` [deep_survey]; hats `s3://nasa-irsa-euclid-dr1/contributed/dr1/hats/reformatted_catalogs/phz_classification_deep_mode` [deep_mode]; hats `s3://nasa-irsa-euclid-dr1/contributed/dr1/hats/reformatted_catalogs/phz_classification_deep_visits` [deep_visits]
- **PHZ galaxy SED catalog** (`euclid.dr1.phz-galaxy-sed`, catalog): hats `s3://nasa-irsa-euclid-dr1/contributed/dr1/hats/reformatted_catalogs/phz_galaxy_sed_wide` [wide]; hats `s3://nasa-irsa-euclid-dr1/contributed/dr1/hats/reformatted_catalogs/phz_galaxy_sed_deep_visits` [deep_visits]
- **PHZ star SED catalog** (`euclid.dr1.phz-star-sed`, catalog): hats `s3://nasa-irsa-euclid-dr1/contributed/dr1/hats/reformatted_catalogs/phz_star_sed_wide` [wide]; hats `s3://nasa-irsa-euclid-dr1/contributed/dr1/hats/reformatted_catalogs/phz_star_sed_deep_visits` [deep_visits]
- **PHZ star template catalog** (`euclid.dr1.phz-star-template`, catalog): hats `s3://nasa-irsa-euclid-dr1/contributed/dr1/hats/reformatted_catalogs/phz_star_template_wide` [wide]; hats `s3://nasa-irsa-euclid-dr1/contributed/dr1/hats/reformatted_catalogs/phz_star_template_deep_survey` [deep_survey]; hats `s3://nasa-irsa-euclid-dr1/contributed/dr1/hats/reformatted_catalogs/phz_star_template_deep_mode` [deep_mode]; hats `s3://nasa-irsa-euclid-dr1/contributed/dr1/hats/reformatted_catalogs/phz_star_template_deep_visits` [deep_visits]
- **PHZ physical parameters catalog** (`euclid.dr1.phz-physical-parameters`, catalog): hats `s3://nasa-irsa-euclid-dr1/contributed/dr1/hats/reformatted_catalogs/phz_physical_parameters_wide` [wide]; hats `s3://nasa-irsa-euclid-dr1/contributed/dr1/hats/reformatted_catalogs/phz_physical_parameters_deep_survey` [deep_survey]; hats `s3://nasa-irsa-euclid-dr1/contributed/dr1/hats/reformatted_catalogs/phz_physical_parameters_deep_mode` [deep_mode]; hats `s3://nasa-irsa-euclid-dr1/contributed/dr1/hats/reformatted_catalogs/phz_physical_parameters_deep_visits` [deep_visits]
- **PHZ NIR physical parameters catalog** (`euclid.dr1.phz-nir-physical-parameters`, catalog): hats `s3://nasa-irsa-euclid-dr1/contributed/dr1/hats/reformatted_catalogs/phz_nir_physical_parameters_wide` [wide]; hats `s3://nasa-irsa-euclid-dr1/contributed/dr1/hats/reformatted_catalogs/phz_nir_physical_parameters_deep_survey` [deep_survey]; hats `s3://nasa-irsa-euclid-dr1/contributed/dr1/hats/reformatted_catalogs/phz_nir_physical_parameters_deep_mode` [deep_mode]; hats `s3://nasa-irsa-euclid-dr1/contributed/dr1/hats/reformatted_catalogs/phz_nir_physical_parameters_deep_visits` [deep_visits]
- **PHZ QSO physical parameters catalog** (`euclid.dr1.phz-qso-physical-parameters`, catalog): hats `s3://nasa-irsa-euclid-dr1/contributed/dr1/hats/reformatted_catalogs/phz_qso_physical_parameters_wide` [wide]; hats `s3://nasa-irsa-euclid-dr1/contributed/dr1/hats/reformatted_catalogs/phz_qso_physical_parameters_deep_survey` [deep_survey]; hats `s3://nasa-irsa-euclid-dr1/contributed/dr1/hats/reformatted_catalogs/phz_qso_physical_parameters_deep_mode` [deep_mode]; hats `s3://nasa-irsa-euclid-dr1/contributed/dr1/hats/reformatted_catalogs/phz_qso_physical_parameters_deep_visits` [deep_visits]
- **SPE redshift catalog - galaxy candidates** (`euclid.dr1.spe-galaxy-candidates`, catalog): tap `euclid_dr1_spectro_z_spe_galaxy_candidates_wide_survey` [wide_survey] (DOI [10.26131/IRSA695](https://doi.org/10.26131/IRSA695)); tap `euclid_dr1_spectro_z_spe_galaxy_candidates_deep` [deep] (DOI [10.26131/IRSA696](https://doi.org/10.26131/IRSA696)); hats `s3://nasa-irsa-euclid-dr1/contributed/dr1/hats/reformatted_catalogs/spectro_z_spe_galaxy_candidates_wide_survey` [wide_survey]; hats `s3://nasa-irsa-euclid-dr1/contributed/dr1/hats/reformatted_catalogs/spectro_z_spe_galaxy_candidates_wide` [wide]; hats `s3://nasa-irsa-euclid-dr1/contributed/dr1/hats/reformatted_catalogs/spectro_z_spe_galaxy_candidates_deep` [deep]; hats `s3://nasa-irsa-euclid-dr1/contributed/dr1/hats/reformatted_catalogs/spectro_z_spe_galaxy_candidates_deep_visits` [deep_visits]
- **SPE redshift catalog - QSO candidates** (`euclid.dr1.spe-qso-candidates`, catalog): hats `s3://nasa-irsa-euclid-dr1/contributed/dr1/hats/reformatted_catalogs/spectro_z_spe_qso_candidates_wide_survey` [wide_survey]; hats `s3://nasa-irsa-euclid-dr1/contributed/dr1/hats/reformatted_catalogs/spectro_z_spe_qso_candidates_wide` [wide]; hats `s3://nasa-irsa-euclid-dr1/contributed/dr1/hats/reformatted_catalogs/spectro_z_spe_qso_candidates_deep` [deep]; hats `s3://nasa-irsa-euclid-dr1/contributed/dr1/hats/reformatted_catalogs/spectro_z_spe_qso_candidates_deep_visits` [deep_visits]
- **SPE redshift catalog - star candidates** (`euclid.dr1.spe-star-candidates`, catalog): hats `s3://nasa-irsa-euclid-dr1/contributed/dr1/hats/reformatted_catalogs/spectro_z_spe_star_candidates_wide_survey` [wide_survey]; hats `s3://nasa-irsa-euclid-dr1/contributed/dr1/hats/reformatted_catalogs/spectro_z_spe_star_candidates_wide` [wide]; hats `s3://nasa-irsa-euclid-dr1/contributed/dr1/hats/reformatted_catalogs/spectro_z_spe_star_candidates_deep` [deep]; hats `s3://nasa-irsa-euclid-dr1/contributed/dr1/hats/reformatted_catalogs/spectro_z_spe_star_candidates_deep_visits` [deep_visits]
- **SPE redshift catalog - classification** (`euclid.dr1.spe-classification`, catalog): tap `euclid_dr1_spectro_z_spe_classification_wide_survey` [wide_survey] (DOI [10.26131/IRSA693](https://doi.org/10.26131/IRSA693)); tap `euclid_dr1_spectro_z_spe_classification_deep` [deep] (DOI [10.26131/IRSA694](https://doi.org/10.26131/IRSA694)); hats `s3://nasa-irsa-euclid-dr1/contributed/dr1/hats/reformatted_catalogs/spectro_z_spe_classification_wide_survey` [wide_survey]; hats `s3://nasa-irsa-euclid-dr1/contributed/dr1/hats/reformatted_catalogs/spectro_z_spe_classification_wide` [wide]; hats `s3://nasa-irsa-euclid-dr1/contributed/dr1/hats/reformatted_catalogs/spectro_z_spe_classification_deep` [deep]; hats `s3://nasa-irsa-euclid-dr1/contributed/dr1/hats/reformatted_catalogs/spectro_z_spe_classification_deep_visits` [deep_visits]
- **SPE redshift catalog - quality** (`euclid.dr1.spe-quality`, catalog): tap `euclid_dr1_spectro_z_spe_quality_wide_survey` [wide_survey] (DOI [10.26131/IRSA697](https://doi.org/10.26131/IRSA697)); tap `euclid_dr1_spectro_z_spe_quality_deep` [deep] (DOI [10.26131/IRSA698](https://doi.org/10.26131/IRSA698)); hats `s3://nasa-irsa-euclid-dr1/contributed/dr1/hats/reformatted_catalogs/spectro_z_spe_quality_wide_survey` [wide_survey]; hats `s3://nasa-irsa-euclid-dr1/contributed/dr1/hats/reformatted_catalogs/spectro_z_spe_quality_wide` [wide]; hats `s3://nasa-irsa-euclid-dr1/contributed/dr1/hats/reformatted_catalogs/spectro_z_spe_quality_deep` [deep]; hats `s3://nasa-irsa-euclid-dr1/contributed/dr1/hats/reformatted_catalogs/spectro_z_spe_quality_deep_visits` [deep_visits]
- **SPE lines catalog - spectral lines** (`euclid.dr1.spe-line-features`, catalog): tap `euclid_dr1_spectro_line_features_spe_line_features_wide_survey` [wide_survey] (DOI [10.26131/IRSA691](https://doi.org/10.26131/IRSA691)); tap `euclid_dr1_spectro_line_features_spe_line_features_deep` [deep] (DOI [10.26131/IRSA692](https://doi.org/10.26131/IRSA692)); hats `s3://nasa-irsa-euclid-dr1/contributed/dr1/hats/reformatted_catalogs/spectro_line_features_spe_line_features_wide_survey` [wide_survey]; hats `s3://nasa-irsa-euclid-dr1/contributed/dr1/hats/reformatted_catalogs/spectro_line_features_spe_line_features_wide` [wide]; hats `s3://nasa-irsa-euclid-dr1/contributed/dr1/hats/reformatted_catalogs/spectro_line_features_spe_line_features_deep` [deep]; hats `s3://nasa-irsa-euclid-dr1/contributed/dr1/hats/reformatted_catalogs/spectro_line_features_spe_line_features_deep_visits` [deep_visits]
- **SPE lines catalog - continuum features** (`euclid.dr1.spe-continuum-features`, catalog): hats `s3://nasa-irsa-euclid-dr1/contributed/dr1/hats/reformatted_catalogs/spectro_line_features_spe_continuum_features_wide_survey` [wide_survey]; hats `s3://nasa-irsa-euclid-dr1/contributed/dr1/hats/reformatted_catalogs/spectro_line_features_spe_continuum_features_wide` [wide]; hats `s3://nasa-irsa-euclid-dr1/contributed/dr1/hats/reformatted_catalogs/spectro_line_features_spe_continuum_features_deep` [deep]; hats `s3://nasa-irsa-euclid-dr1/contributed/dr1/hats/reformatted_catalogs/spectro_line_features_spe_continuum_features_deep_visits` [deep_visits]
- **SPE lines catalog - atomic indices** (`euclid.dr1.spe-atomic-indices`, catalog): hats `s3://nasa-irsa-euclid-dr1/contributed/dr1/hats/reformatted_catalogs/spectro_line_features_spe_atomic_indices_wide_survey` [wide_survey]; hats `s3://nasa-irsa-euclid-dr1/contributed/dr1/hats/reformatted_catalogs/spectro_line_features_spe_atomic_indices_wide` [wide]; hats `s3://nasa-irsa-euclid-dr1/contributed/dr1/hats/reformatted_catalogs/spectro_line_features_spe_atomic_indices_deep` [deep]; hats `s3://nasa-irsa-euclid-dr1/contributed/dr1/hats/reformatted_catalogs/spectro_line_features_spe_atomic_indices_deep_visits` [deep_visits]
- **SPE lines catalog - molecular indices** (`euclid.dr1.spe-molecular-indices`, catalog): hats `s3://nasa-irsa-euclid-dr1/contributed/dr1/hats/reformatted_catalogs/spectro_line_features_spe_molecular_indices_wide_survey` [wide_survey]; hats `s3://nasa-irsa-euclid-dr1/contributed/dr1/hats/reformatted_catalogs/spectro_line_features_spe_molecular_indices_wide` [wide]; hats `s3://nasa-irsa-euclid-dr1/contributed/dr1/hats/reformatted_catalogs/spectro_line_features_spe_molecular_indices_deep` [deep]; hats `s3://nasa-irsa-euclid-dr1/contributed/dr1/hats/reformatted_catalogs/spectro_line_features_spe_molecular_indices_deep_visits` [deep_visits]
- **SPE galaxy models catalog** (`euclid.dr1.spe-galaxy-models`, catalog): hats `s3://nasa-irsa-euclid-dr1/contributed/dr1/hats/reformatted_catalogs/spectro_model_spe_galaxy_models_wide_survey` [wide_survey]; hats `s3://nasa-irsa-euclid-dr1/contributed/dr1/hats/reformatted_catalogs/spectro_model_spe_galaxy_models_wide` [wide]; hats `s3://nasa-irsa-euclid-dr1/contributed/dr1/hats/reformatted_catalogs/spectro_model_spe_galaxy_models_deep` [deep]; hats `s3://nasa-irsa-euclid-dr1/contributed/dr1/hats/reformatted_catalogs/spectro_model_spe_galaxy_models_deep_visits` [deep_visits]
- **SPE QSO models catalog** (`euclid.dr1.spe-qso-models`, catalog): hats `s3://nasa-irsa-euclid-dr1/contributed/dr1/hats/reformatted_catalogs/spectro_model_spe_qso_models_wide_survey` [wide_survey]; hats `s3://nasa-irsa-euclid-dr1/contributed/dr1/hats/reformatted_catalogs/spectro_model_spe_qso_models_wide` [wide]; hats `s3://nasa-irsa-euclid-dr1/contributed/dr1/hats/reformatted_catalogs/spectro_model_spe_qso_models_deep` [deep]; hats `s3://nasa-irsa-euclid-dr1/contributed/dr1/hats/reformatted_catalogs/spectro_model_spe_qso_models_deep_visits` [deep_visits]
- **SPE star models catalog** (`euclid.dr1.spe-star-models`, catalog): hats `s3://nasa-irsa-euclid-dr1/contributed/dr1/hats/reformatted_catalogs/spectro_model_spe_star_models_wide_survey` [wide_survey]; hats `s3://nasa-irsa-euclid-dr1/contributed/dr1/hats/reformatted_catalogs/spectro_model_spe_star_models_wide` [wide]; hats `s3://nasa-irsa-euclid-dr1/contributed/dr1/hats/reformatted_catalogs/spectro_model_spe_star_models_deep` [deep]; hats `s3://nasa-irsa-euclid-dr1/contributed/dr1/hats/reformatted_catalogs/spectro_model_spe_star_models_deep_visits` [deep_visits]
- **MER catalog FITS files** (`euclid.dr1.mer-catalog-files`, catalog): s3 `s3://nasa-irsa-euclid-dr1/dr1/catalogs/MER_FINAL_CATALOG/`
- **PHZ catalog FITS files** (`euclid.dr1.phz-catalog-files`, catalog): s3 `s3://nasa-irsa-euclid-dr1/dr1/catalogs/PHZ_PF_OUTPUT_CATALOG/`; s3 `s3://nasa-irsa-euclid-dr1/dr1/catalogs/PHZ_PF_OUTPUT_FOR_L3/`; s3 `s3://nasa-irsa-euclid-dr1/dr1/catalogs/PHZ_DEEP_OUTPUT_CATALOG/`
- **SPE catalog FITS files** (`euclid.dr1.spe-catalog-files`, catalog): s3 `s3://nasa-irsa-euclid-dr1/dr1/catalogs/SPE_PF_OUTPUT_CATALOG/`
- **VIS calibrated-frame catalogs** (`euclid.dr1.vis-frame-catalog`, catalog): s3 `s3://nasa-irsa-euclid-dr1/dr1/catalogs/VIS_CAL_CATALOG/`
- **NISP calibrated-frame catalogs** (`euclid.dr1.nir-frame-catalog`, catalog): s3 `s3://nasa-irsa-euclid-dr1/dr1/catalogs/NIR_CAL_CATALOG/`
- **VIS stacked-frame catalogs** (`euclid.dr1.vis-stack-catalog`, catalog): s3 `s3://nasa-irsa-euclid-dr1/dr1/catalogs/VIS_STA_CATALOG/`
- **NISP stacked-frame catalogs** (`euclid.dr1.nir-stack-catalog`, catalog): s3 `s3://nasa-irsa-euclid-dr1/dr1/catalogs/NIR_STA_CATALOG/`
- **Calibration products** (`euclid.dr1.calibration-products`, calibration): s3 `s3://nasa-irsa-euclid-dr1/dr1/calproductsDR1/`
- **Object ID to TILE ID association table** (`euclid.dr1.objectid-tileid-association`, table): tap `euclid.euclid_dr1_objectid_tileid`
- **Object ID to spectral file association table** (`euclid.dr1.objectid-spectrafile-association`, table): tap `euclid.objectid_spectrafile_association_dr1`
- **CAOM observation table** (`euclid.dr1.caom-observation`, table): tap `euclid.observation_euclid_dr1`
- **CAOM plane table** (`euclid.dr1.caom-plane`, table): tap `euclid.plane_euclid_dr1`
- **CAOM artifact table** (`euclid.dr1.caom-artifact`, table): tap `euclid.artifact_euclid_dr1`
- **Planned survey coverage** (`euclid.dr1.planned-coverage`, table): moc <https://irsa.ipac.caltech.edu/data/MOC/euclid_planned_coverage.moc.fits>

## Subsets

- `[wide_survey]`: The Euclid Wide Survey, the standard survey; wide MER tiles (IDs start with 102)
- `[wide]`: PHZ and SPE table suffix _wide; not defined by IRSA
- `[deep_survey]`: The Euclid Deep Survey: deep stacks of the Euclid Deep Fields North, South and Fornax; deep MER tiles (IDs start with 101)
- `[deep]`: SPE table suffix _deep; not defined by IRSA
- `[deep_mode]`: Other fields deep enough to need the deep tiling but not in the Deep Survey: the auxiliary fields COSMOS, CDFS and AEGIS
- `[wide_mode]`: Other fields on the wide tiling, neither Wide Survey nor deep-field visits (e.g. fields from the PSF-calibration campaign's thermal-stabilization period, Jan/Feb 2024)
- `[deep_visits]`: Single-pass visit mosaics of the deep fields, on wide tiles

## Tutorials

- [MER Image Mosaics](https://caltech-ipac.github.io/irsa-tutorials/euclid-intro-mer-images/): uses `euclid.dr1.mer-mosaic`
- [MER Catalogs](https://caltech-ipac.github.io/irsa-tutorials/euclid-intro-mer-catalog/): uses `euclid.dr1.mer-catalog`, `euclid.dr1.mer-catalog-photometry`, `euclid.dr1.mer-mosaic`
- [SIR 1D Spectra](https://caltech-ipac.github.io/irsa-tutorials/euclid-intro-1d-spectra/): uses `euclid.dr1.sir-spectra`, `euclid.dr1.objectid-spectrafile-association`, `euclid.dr1.spe-galaxy-candidates`, `euclid.dr1.mer-catalog`
- [PHZ Catalogs](https://caltech-ipac.github.io/irsa-tutorials/euclid-intro-phz-catalog/): uses `euclid.dr1.phz-photo-z`, `euclid.dr1.phz-classification`, `euclid.dr1.mer-catalog`, `euclid.dr1.mer-mosaic`, `euclid.dr1.sir-spectra`, `euclid.dr1.objectid-spectrafile-association`, `euclid.dr1.spe-galaxy-candidates`
- [SPE Catalogs](https://caltech-ipac.github.io/irsa-tutorials/euclid-intro-spe-catalog/): uses `euclid.dr1.spe-galaxy-candidates`, `euclid.dr1.spe-line-features`, `euclid.dr1.spe-quality`, `euclid.dr1.spe-classification`, `euclid.dr1.mer-catalog`, `euclid.dr1.phz-photo-z`, `euclid.dr1.sir-spectra`, `euclid.dr1.objectid-spectrafile-association`
- [DR1 HATS Catalogs: Introduction](https://caltech-ipac.github.io/irsa-tutorials/euclid-dr1-hats-intro/): uses `euclid.dr1.mer-catalog`, `euclid.dr1.sir-spectra`
- [Merged Objects Catalog: Introduction](https://caltech-ipac.github.io/irsa-tutorials/euclid-q1-hats-intro/): uses `euclid.q1.merged-objects`
- [Merged Objects Catalog: Magnitudes](https://caltech-ipac.github.io/irsa-tutorials/euclid-q1-hats-magnitudes/): uses `euclid.q1.merged-objects`
- [HATS with LSDB](https://caltech-ipac.github.io/irsa-tutorials/irsa-hats-with-lsdb/): uses `euclid.q1.merged-objects`
- [Euclid Cloud Access](https://caltech-ipac.github.io/irsa-tutorials/euclid-cloud-access/): uses `euclid.dr1.mer-mosaic`, `euclid.dr1.mer-catalog`, `euclid.dr1.mer-catalog-files`, `euclid.dr1.sir-spectra`, `euclid.dr1.objectid-spectrafile-association`
- [Galaxy Clusters](https://caltech-ipac.github.io/irsa-tutorials/euclid-clusters-tutorial/): uses `euclid.q1.mer-catalog`, `euclid.q1.phz-photo-z`
- [Early Release Observations (ERO) - Star Clusters](https://caltech-ipac.github.io/irsa-tutorials/euclid-ero/): uses `euclid.ero.stacks`

## Tools

- [Euclid Data Explorer](https://irsa.ipac.caltech.edu/applications/euclid): Search Q1 data by position, Tile ID or Object ID
- [Gator (Euclid)](https://irsa.ipac.caltech.edu/cgi-bin/Gator/nph-scan?projshort=Euclid): Catalog search
- [splitsci.py](https://irsa.ipac.caltech.edu/data/Euclid/q2/splitsci.py): Split Q2 DET files into SCI/FLG/RMS
- [integrity_check.sh](https://irsa.ipac.caltech.edu/data/Euclid/q2/integrity_check.sh): Verify Q2 downloads against checksums.sha256
- [EuclidExtractor](https://irsa.ipac.caltech.edu/data/Euclid/q2/EuclidExtractor/): Compute the Q2 PSFEx PSF model for chosen options (see Euclid_data_extraction.ipynb)

## Identifiers

- **TILE ID**: 9-digit MER tile; organizes MER products (e.g. `102018211`)
- **Observation ID**: Organizes Q1 VIS/NIR frame directories; zero-padded to 6 characters in Q2 filenames (e.g. 067070) (e.g. `2681`)
- **object_id**: Join key across MER, PHZ, SPE catalogs and the HATS merged objects
- **SIA obs_id**: Tile ID + instrument; tile ID can be derived from it (T05)

## Docs

- [IRSA Euclid tutorials](https://caltech-ipac.github.io/irsa-tutorials/euclid/)
- [Euclid Archive at IRSA User Guide](https://irsa.ipac.caltech.edu/data/Euclid/docs/euclid_archive_at_irsa_user_guide.pdf)
- [ESA Q1 Data Product Definitions](https://euclid.esac.esa.int/dr/q1/dpdd/)
- [Euclid Q2 paper](https://arxiv.org/abs/2606.25883)
- [Euclid Data Explorer known issues](https://irsa.ipac.caltech.edu/docs/known_issues/euclidbugslist.html)
