# Known Issues

## Phi / Psi mixed up in model
Phi and Psi Euler angles seem to be switched positions in the simulation model. Any vectors for Euler angles needs to be updated to be [Psi, Theta, Phi] to be compatible with standard blocks that take Euler angles in ZYX rotation order. Rotation matricies will need to be checked. 

- [ ]  Phi / Psi relabeled
- [ ] Phi and Psi inputs switched in controller
- [ ] Rotation Matrices corrected