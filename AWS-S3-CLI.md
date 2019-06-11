# AWS S3 CLI

## Install AWS CLI

Install Python

In Console write:

`pip install awscli`

`pip install --user --upgrade aws` **actualiza aws cli**

`aws configure` **Comando para introducir las credenciales**

`aws s3 ls` **Muestra los buckets que tenemos**

`aws s3 ls s3://<bucketname> --recursive` **Muestra todos los archivos contenidos en ese bucket**

`aws s3 mb s3://<bucketname> --region us-east-1` **Crea Bucket con el nombre <bucket name> en la region us-east-1**

`aws s3 cp <filename> s3://<bucketname>` **Copia archivo que tengo local a AWS S3**

`aws s3 cp <filename> s3://<bucketname>/<newfilename>` **Copia archivo que tengo local a AWS S3 con nuevo nombre**

`aws s3 cp . s3://<bucketname> --recursive` **Copia todos los archivos que tengo en el directorio donde estoy parado**

`aws s3 cp s3://<bucketname>/<filename> .\<localdirectory>\<newfilename>` **Descarga el archivo que esten en AWS S3 y los guarda en nuestra computadora. **

`aws s3 cp s3://<bucketname>/<filename> .\<localdirectory> --recursive` **Descarga todos los archivos que esten en AWS S3 y los guarda en nuestra computadora.**

`aws s3 cp s3://<bucketname1> s3://<bucketname2> --recursive`** Copia todos los archivos de <bucketname1> a <bucketname2>**

`aws s3 mv s3://<bucketname> s3://<bucketname2> --recursive` **Mueve todos los archivos de <bucketname1> a <bucketname2>**

`aws s3 rb s3://<bucketname>` **Borra un bucket vacio**

`aws s3 rb s3://<bucketname> --force` **Borra un bucket con información**

`aws s3 rm s3://<bucketname>/<filename>` **Borra un archivo**

`aws s3 rm s3://<bucketname>/<foldername>` **Borra todos los archivos de ese <foldername>**