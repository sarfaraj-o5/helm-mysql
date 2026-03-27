To render chart templates locally and display the output to check if everything is correct:

helm template mysql

Execute the following helm install command to deploy our mysql chart in the Kubernetes cluster.
helm install mysql-release ./mysql

Now the chart is installed. Note that installing a Helm chart creates a new release object. The release above is named mysql-release.

To keep a track of a release’s state, or to re-read configuration information, you can use Helm status:
helm package <path_to_Chart.yaml>

This command creates an archive like mysql-0.1.0.tgz, with which you can share your chart with others. For instance, you can upload this file to the Helm repository.

You can also delete the sample deployment using delete command. For example,
helm delete mysql-release

Upgrade a release
Helm provides a way to perform an install or an upgrade as a single command. Use Helm upgrade with the --install command. This will help Helm to see if the release is already installed. If not, it will run an install. If it is, then the existing release will be upgraded.
helm upgrade --install <relese_name> --values <values file><chart directory> 
