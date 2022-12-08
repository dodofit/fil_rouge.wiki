Machines GPU setup (sous /data/dfitton) : gpu4 et gpu5. Pour s'y connecter:
`ssh dfitton-21@gpu4.enst.fr`

Machines CPU setup (sous /data/dfitton) : lamedell15. Pour s'y connecter:
`ssh dfitton-21@lamedell15.enst.fr`

Pour setup, j'ai installé miniconda :
`curl https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh -o Miniconda3-latest-Linux-x86_64.sh`
,
`bash Miniconda3-latest-Linux-x86_64.sh`

Puis, si conda ne fonctionne pas:
`eval "$(/data/dfitton-21/miniconda3/bin/conda shell.bash hook)"`


puis fait tourner le ichier setup.py du github en utilisant ces commandes:
`python setup.py build `
`npython setup.py install`

Pour checker l'utilisation GPU des machines: `nvidia-smi`. 
Pour checker l'utilisation CPU et mémoire des machines: `htop`. 
N'utiliser que les machines qui sont à moins de 50% d'utilisation. Ne pas utiliser plus d'un tiers de la RAM et du CPU.
