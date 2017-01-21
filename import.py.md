
Antes de ejecutar el script import.py debe configurar estas variables de entorno en su .bashrc, este generalmente se encuenta ubicado en su carpeta /home

    export GISBASE="/usr/lib64/grass70"
    export PATH="$PATH:$GISBASE/bin:$GISBASE/script:$GISBASE/lib"
    export PYTHONPATH="${PYTHONPATH}:$GISBASE/etc/python/"
    export PYTHONPATH="${PYTHONPATH}:$GISBASE/etc/python/grass"
    export PYTHONPATH="${PYTHONPATH}:$GISBASE/etc/python/grass/script"
    export LD_LIBRARY_PATH="$LD_LIBRARY_PATH:$GISBASE/lib"
    export GIS_LOCK=$$
    export GISRC="$HOME/.grass7/rc"
