# multiRegionHeaterRadiation — Cluster Repair & Run Guide

Run every command below from inside the case folder on the cluster
(`cd multiRegionHeaterRadiation` first). All content was verified
byte-for-byte against a clean OpenFOAM v2512 tutorial copy on a
separate working machine before being written here.

---

## Step 0 — Confirm which files are actually empty

```bash
find . -type f -empty
```

You should see 11 files: 5× `decomposeParDict`, plus the 6 listed below.
If your list differs from this, stop and re-check before continuing —
the rest of this guide assumes exactly this set.

---

## Step 1 — Recreate the two files with real content

These are not symlinks — they hold actual dictionary content.

```bash
cat > constant/bottomAir/turbulenceProperties << 'EOF'
/*--------------------------------*- C++ -*----------------------------------*\
| =========                 |                                                 |
| \\      /  F ield         | OpenFOAM: The Open Source CFD Toolbox           |
|  \\    /   O peration     | Version:  v2512                                 |
|   \\  /    A nd           | Website:  www.openfoam.com                      |
|    \\/     M anipulation  |                                                 |
\*---------------------------------------------------------------------------*/
FoamFile
{
    version     2.0;
    format      ascii;
    class       dictionary;
    object      turbulenceProperties;
}
// * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * //
simulationType  laminar;
// ************************************************************************* //
EOF
```

```bash
cat > constant/heater/thermophysicalProperties << 'EOF'
/*--------------------------------*- C++ -*----------------------------------*\
| =========                 |                                                 |
| \\      /  F ield         | OpenFOAM: The Open Source CFD Toolbox           |
|  \\    /   O peration     | Version:  v2512                                 |
|   \\  /    A nd           | Website:  www.openfoam.com                      |
|    \\/     M anipulation  |                                                 |
\*---------------------------------------------------------------------------*/
FoamFile
{
    version     2.0;
    format      ascii;
    class       dictionary;
    object      thermophysicalProperties;
}
// * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * * //
thermoType
{
    type            heSolidThermo;
    mixture         pureMixture;
    transport       constIso;
    thermo          hConst;
    equationOfState rhoConst;
    specie          specie;
    energy          sensibleEnthalpy;
}
mixture
{
    specie
    {
        molWeight   12;
    }
    transport
    {
        kappa   80;
    }
    thermodynamics
    {
        Hf      0;
        Cp      450;
    }
    equationOfState
    {
        rho     8000;
    }
}
// ************************************************************************* //
EOF
```

---

## Step 2 — Recreate the 4 flattened `*Properties` symlinks

These were symlinks in the original tutorial; the transfer flattened
them into dead empty files. Their targets (`heater/radiationProperties`,
`bottomAir/radiationProperties`, `bottomAir/thermophysicalProperties`)
were never in the empty-file list, so they should already be intact.

```bash
rm -f constant/leftSolid/radiationProperties
ln -s ../heater/radiationProperties constant/leftSolid/radiationProperties

rm -f constant/rightSolid/radiationProperties
ln -s ../heater/radiationProperties constant/rightSolid/radiationProperties

rm -f constant/topAir/radiationProperties
ln -s ../bottomAir/radiationProperties constant/topAir/radiationProperties

rm -f constant/topAir/thermophysicalProperties
ln -s ../bottomAir/thermophysicalProperties constant/topAir/thermophysicalProperties
```

---

## Step 3 — Recreate the 5 `decomposeParDict` symlinks

Every region shares one `decomposeParDict` via a symlink back to
`system/decomposeParDict`.

```bash
for region in bottomAir topAir heater leftSolid rightSolid
do
    rm -f "system/$region/decomposeParDict"
    ln -s ../decomposeParDict "system/$region/decomposeParDict"
done
```

---

## Step 4 — Verify nothing is empty anymore

```bash
find . -type f -empty
```

This must print **nothing** before continuing to Step 5.

---

## Step 5 — Run the full case

```bash
blockMesh

topoSet

rm -rf 0
cp -r 0.orig 0

splitMeshRegions -cellZones -overwrite

for region in heater leftSolid rightSolid
do
    for f in rho nut alphat epsilon k U p_rgh qr G IDefault
    do
        rm -f "0/$region/$f"
    done
done

for region in bottomAir topAir heater leftSolid rightSolid
do
    changeDictionary -region "$region"
done

for region in bottomAir topAir
do
    viewFactorsGen -region "$region"
done

chtMultiRegionSimpleFoam

foamToEnsight -allRegions
```

---

## Notes

- Run Step 5's commands one at a time rather than all at once the
  first time through, so any failure is caught immediately rather
  than letting a later step run on bad input.
- If any command fails with a version-related error, confirm the
  correct OpenFOAM environment is active before troubleshooting
  further — check whatever mechanism this cluster uses to expose
  OpenFOAM on `PATH`.
- This sequence has been verified end-to-end (including a
  deliberately-corrupted-then-repaired copy, diffed byte-for-byte
  against a known-good source) on a separate machine before being
  documented here.
