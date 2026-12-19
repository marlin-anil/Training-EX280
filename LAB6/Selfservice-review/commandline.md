

#create template project
oc create-bootstrap-project-template -o yaml > template.yaml #ini akan di redirect ke template.yaml yang akan kita edit lagi untuk bagian limite range dan 

#apply 
oc create -f template.yaml -n openshift-config
#aktifkan 
oc edit projects.config.openshift.io cluster
tambahkan bagian berikut
spec:
  projectRequestTemplate: project-request #project-request ini diambil dari nama object atau metadata.name yang di define pada template.yaml

# permintaan create quota
oc create quota namaquota --hard=requests.memory=2Gi,limits.memory=4Gi

#perintah deploy apps
oc create deployement namaaplikasi --image namaregistry



