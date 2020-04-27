### Creating an S3 Bucket
1. Select the S3 service from the AWS Management Console under the Storage section
2. Create Bucket
    - Bucket names must be at least 3 and no more than 63 characters long.
    - Bucket names can contain lowercase letters, numbers, periods, and/or hyphens. Each label must start and end with a lowercase letter or a number.
    - Bucket names must not be formatted as an IP address (for example, 192.168.1.1).
3. Goto: Amazon S3 > mydreamsbucket43543
4. Create Folder 
5. Upload a picture
   - Metadata Metadata is a set of name-value pairs. You cannot modify object metadata after it is uploaded.
      | Header | Value |
       | ------------- | ------------- |
       |x-amz-meta-imagetype |logo |
       |x-amz-meta-imagestatus |current|
       |Content-Type | picture |
6. Storage class 
   - standard

### Granting Public Access to an S3 Object
1. Goto Amazon S3 > mydreamsbucket43543 > Permissions
2. Click Edit for the Block public access
3. Type `confirm`
4. Right-click on the image
5. Manage public permissions
   - Grant public read access to this object(s)
