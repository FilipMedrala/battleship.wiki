# Comments

There was literally no BUG, FIXME or TODO comments found in the entire code base. I searched all of the source code for those keywords and found no result

**However** I did manage to find some problems with the program. I'll note them here

## BUGS

1. It appears that the UI and click detection is quite misaligned on the ship placement interface aka Deploying (Fixed!)

2. The deployment controller Up/Down Left/Right button will not change once the Left/Right button has been clicked (Fixed!)

## TODO

1 of the sound effect assets appears to be missing, the asset is \bin\Debug\Resources\sounds\siren.wav

we either need to replace it or remove it