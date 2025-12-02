## Modifications de la GUI
Pour modifier la GUI il faut ouvrir le fichier gui.ui avec QtDesigner.
L'exécutable se trouve dans l'environnement Conda qui à été créé.

Dans Windows : `"C:\Users\admin\anaconda3\envs\people_tracking\Lib\site-packages\PySide6\designer.exe"`

Dans Linux : `/home/admin/miniconda3/envs/people_tracking/Lib/site-packages/PySide6/designer`
Et ensuite il sera possible de modifier l'UI.

Une fois les modifications faites pour appliquer les changements
lancer dans le terminal avec l'environnement python activé :
`pyside6-uic gui.ui -o app_gui.py`