ssh uaf-10
git clone --recursive git@github.com:cmstas/WVZLooper.git
cd WVZLooper
source setup.sh
make -j
export WVZ_DATA_PATH=/nfs-7/userdata/phchang
sh runall.sh -b v9_nom -v v0.1.21 -t WVZMVA # cf. https://gitlab.cern.ch/tdr/notes/AN-19-144/-/blob/d9ea7909671d6b0073e9995e63aa9f526ddfc80c/aliases.tex#L147
