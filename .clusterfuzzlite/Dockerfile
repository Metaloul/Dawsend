# Image de construction des cibles de fuzzing (Rust nightly + cargo-fuzz), épinglée
# par empreinte ; Dependabot la met à jour.
FROM gcr.io/oss-fuzz-base/base-builder-rust@sha256:354cda6dc7148d929573b70399280ca2ae7768ddd1cf9b6bca4872e5e361ec2d
COPY . $SRC/dawsend
WORKDIR $SRC/dawsend
COPY .clusterfuzzlite/build.sh $SRC/
