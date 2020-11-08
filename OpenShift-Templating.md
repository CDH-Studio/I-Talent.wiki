## Setting up the I-Talent project based on the template
Once you have created a new project from the described steps above, you'll need to configure a bit OpenShift to properly work
1. Ensure that the routes have SSL/HTTPS enabled
  - For every route, check "Secure route" and make sure "Insecure Traffic" is set to Redirect
2. Set up webhooks in GitHub to trigger the build of images
  - The OpenShift config should be already set, you'll only need to add webhooks in GitHub to send in the JSON format and specify the OpenShift webhook link
3. Set up database
  - Once the backend container is up, you'll need to migrate the database `yarn migrate` and seed the database with the options `yarn seed`

## Creating a template file from an existing project
1. Execute the following command (assuming you have the oc CLI, have authenticated yourself and selected the desired project), after `oc get` you can specify any [<object_type>](https://docs.openshift.com/container-platform/3.9/cli_reference/basic_cli_operations.html#object-types)

```shell
oc get secrets,is,bc,dc,svc,route,pvc -o yaml > mytemplate.yml
```
> Note: You'll need to clean up the template file by removing any lines containing IP addresses, mention to the old resources, and to the old project. (delete any line that has attributes such as `status`,`image`,`uid`,`creationTimestamp`,`resourceVersion`, and most annotation starting with `openshift.io/generated-by`)

> Note 2.0: Only keep the secrets that you'll need, same goes with services, deploy configurations, ...

> Note 3.0: For the provisioned storage to work, you must remove the annotations, except for the `storage-provisioner`, 
>
> __ex:__
> ```yaml
> - apiVersion: v1
>    kind: PersistentVolumeClaim
>    metadata:
>      annotations:
>        volume.beta.kubernetes.io/storage-provisioner: kubernetes.io/aws-ebs
>      finalizers:
>        - kubernetes.io/pvc-protection
>      name: postgresql
>      namespace: italent-uat
>      selfLink: /api/v1/namespaces/italent-uat/persistentvolumeclaims/postgresql
>    spec:
>      accessModes:
>        - ReadWriteOnce
>      resources:
>        requests:
>          storage: 1Gi
>      storageClassName: gp2-resize-encrypted
> ```

2. Add this to the top of the file
```yml
kind: "Template"
```
3. Rename `items` to `objects` at the third line
4. Remove at the end of the file
```yml
kind: "List"
metadata: .....
```

## Creating a new project based on that template file
1. You'll need to create a new project, ex:
```shell
oc new-project italent-uat --description="UAT server for I-Talent (HR talent tracking tool)" --display-name="ITalent-uat"
```
2. You'll need to create the appropriate image streams specified in the template file __(skip this step if your template has your imagestreams)__
```shell
oc create imagestream frontend
oc create imagestream backend
```
3. Specify your secrets in the OpenShift dashboard __(skip this step if your template has your secrets)__
4. Apply your template to the create project (specify any params by passing `-p PARAM=VALUE` to the command), ex:
```shell
oc new-app --file ./myTemplate.yml
```

## Deleting a project
If you messed up and need to start over, deleting your project is a good option:
```shell
oc delete project italent-uat
```