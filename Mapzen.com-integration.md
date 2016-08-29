### Managing the S3 uploads bucket

```sh
# install awscli
$ brew install awscli

# set up credentials, you will need access key and secret key.
# default region name and output format can be set to blank
$ aws configure --profile uploads

# test
$ aws s3 --profile uploads ls s3://mapzen-uploads/play/

# deleting a user dir
# remove --dryrun when ready to run for real
$ aws s3 rm --recursive s3://mapzen-uploads/play/dev-634b388c1ddb3a884b921c906e107004/ --dryrun --profile uploads
```

List of uploads:

https://dev.mapzen.com/api/uploads?app=play

(Must be logged in to view)

No uploads - empty array: 
```json
{
    "uploads": [ ]
}
```

Not logged in response. note the array
```json
{
    "Error": [ "Not logged in." ]
}
```