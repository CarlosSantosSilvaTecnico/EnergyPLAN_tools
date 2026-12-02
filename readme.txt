#GIT BASH
# unix commands ls (dir) cd .. cd "Carlos Silva" as cd\Carlos Silva


# configurar nome e email
git config --global user.name "CarlosSantosSilvaTecnico"
git config --global user.email "carlos.santos.silva@tecnico.ulisboa.pt"



# Configurar uma pasta como repositorio
git init
git add filename




#connect to the remote GitHub
$ git remote add origin https://github.com/CarlosSantosSilvaTecnico/EnergyPLAN_tools.git



# because it is a large file
gir lfs track "EPLANOptGUI.exe"


# add the file to the repository
git add EPLANOptGUI.exe



#comit the file 
git commit -m "EPLANOptGUI.exe comit"


# Upload the file
git push -u origin master





#read repository
git pull origin master

#adicionar ficherio a paste e depor fazer lfs because it is a large file
git lfs track "ficheiro"
git commit - m "ficheiro commit"
git push origin master

