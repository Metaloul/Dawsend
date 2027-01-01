# Image de construction des cibles de fuzzing (Rust nightly + cargo-fuzz), épinglée
# par empreinte ; Dependabot la met à jour.
FROM gcr.io/oss-fuzz-base/base-builder-rust@sha256:b8b9f2da8f7e1a987ab1360e952c0a15caf63e028aa5603a6c335acce298a406
COPY . $SRC/dawsend
WORKDIR $SRC/dawsend
COPY .clusterfuzzlite/build.sh $SRC/
