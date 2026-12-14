# Hungarian catalog for WordCraft HU

The original Hungarian catalogs are from the supplied craft-i18n snapshot pinned by `craft-i18n.rev`
(`02f5956811881daad9ea25c87501671b1e140a97`), under MIT OR Apache-2.0. Original attribution and licences
are included. The Hungarian catalogs in the supplied newer snapshot are byte-identical.

The local app catalog adds Hungarian translations based on the English source and other locale keys;
existing Hungarian wording is kept except for four English leftovers in the effective lookup table.
These additions are AI-assisted and have not yet been reviewed in the running UI by a native speaker.
The common catalog is unchanged. The English keys, command IDs, field syntax and document contents
are not changed by the catalog. `build.rs` uses the local Hungarian catalogs instead of the upstream
Hungarian pair; all other languages are still read from `CRAFT_I18N_DIR` as before.
