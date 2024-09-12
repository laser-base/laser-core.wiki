# Purpose

This page is created to document the earliest work being done on the LASER-Cholera model. At this time, the development work is on its 4th day, so we're just getting started here.

# Spec

https://gilesjohnr.github.io/MOSAIC-docs/model-description.html#eq:system

# Branch

https://github.com/InstituteforDiseaseModeling/laser/tree/cholera

Note that there's a branch called 'cholera' and a top-level script called cholera.py, but the code at this time is still in the nnmm subdirectory.

# Key changes:

- [No EULAs](https://github.com/InstituteforDiseaseModeling/laser/tree/cholera)
- [Environmental Transmission Route](https://github.com/InstituteforDiseaseModeling/laser/blob/cholera/nnmm/mods/transmission.py#L136)
- [New parameters](https://github.com/InstituteforDiseaseModeling/laser/blob/cholera/nnmm/cholera.py#L47)

# Initial Results

## Contact transmission only

![Screenshot from 2024-09-11 17-12-29](https://github.com/user-attachments/assets/d5488db7-a00e-4fe2-bd0c-f3fe638d9b48)

## Enviro transmission only (very slow decay)

![Screenshot from 2024-09-12 09-08-46](https://github.com/user-attachments/assets/3babe0be-0237-4641-8d46-9dce29f78efc)

## Enviro transmission only (faster decay)

![Screenshot from 2024-09-12 09-08-46](https://github.com/user-attachments/assets/8e5386cd-63c6-480f-9c9b-5a236ec178d0)

## Combined transmission

![Screenshot from 2024-09-11 22-03-32](https://github.com/user-attachments/assets/d1079001-f0fb-4a47-8cb9-95e58104e0e8)
