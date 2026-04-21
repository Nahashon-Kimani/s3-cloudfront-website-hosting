# AWS S3 & CloudFront Website Hosting Guide
This guide walks you through hosting your website on AWS S3 with CloudFront CDN distribution.

## Prerequisites
- Website files ready for upload (excluding `index-2.html` initially)
- Please do not upload it as a zip file, upload files themselves while maintaining folder structure. 

---

## Part 1: Initial Setup - Create S3 Bucket and CloudFront Distribution

### Step 1: Create an S3 Bucket
#### Via AWS Management Console:

1. Select region closest to your users, mostly N.Virginia or Ireland region.
2. Go to [AWS S3 Console](https://s3.console.aws.amazon.com/)
3. Click **Create bucket**
4. Enter bucket name (e.g., `yoursite.com` or `yoursite-bucket`)
   - Bucket names must be globally unique and follow DNS naming rules
5. **Uncheck** "Block all public access" (we'll use CloudFront for delivery)
6. Check "I acknowledge that the current settings might result in this bucket and the objects within becoming public"
7. Click **Create bucket**



### Step 2: Enable Static Website Hosting
1. In bucket Properties, go to **Static website hosting**
2. Click **Edit**
3. Select **Enable**
4. On Hosting Type Select **Host a static website**
5. Set **Index document** to `index.html`
6. Click **Save changes**
7. Copy the **Bucket website endpoint** and note it somewhere.


### Step 3: Upload Website Files to S3
1. Open your S3 bucket
2. Click **Upload**
3. Select all files and folders **EXCEPT** `index-2.html`:
   - `index.html`
   - `assets/` (entire folder)
   - `vendor/` (entire folder)
4. Click **Upload**


### Step 4: Update the bucket Policy
1. Click on the **Permissions** tab of the bucket created above
2. Edit the **Bucket Policy** to 
```bash
   {
      "Version": "2012-10-17",
      "Statement": [
         {
               "Sid": "PublicReadGetObject",
               "Effect": "Allow",
               "Principal": "*",
               "Action": "s3:GetObject",
               "Resource": "arn:aws:s3:::your-bucket-name/*"
         }
      ]
   }
```
3. Test the working website by pasting on the browswer the copied **Bucket website endpoint.**

**Congratulations you have hosted your first website on S3**

**Next step, caching it using Amazon CloudFront**
























### Step 5: Create CloudFront. 
#### Via AWS Management Console:

1. Go to [CloudFront Console](https://us-east-1.console.aws.amazon.com/cloudfront/v4/home)
2. Click **Create distribution**
3. Select **Free** then Click on **Next**
4. Enter distribution name (e.g., `yoursite-cfn`), 
5. Leave the other configurations as default, then click **Next**
6. **Origin Type:**
   - Select your S3 bucket as the origin, S3 created above. 
7. **Settings - Origin and Cache Settings:**
   - Origin Setting: **Use recommended origin settings**
   - Cache settings: **Customize cache settings** but leave everything **default**
   - Click **Next**
8. **Enable Security:**
   - Review then click **Next**
9. Review and Click **Create distribution**
10. Copy and Save the CloudFront domain name (e.g., `d123abc.cloudfront.net`)
11. Wait until the CloudFront distribution is past **Deploying** stage in the **Last modified**


### Step 6: Update S3 Bucket Configuration
#### A. Remove S3 Static Website Hosting:
1. Go to S3 Bucket created above **Properties**
2. Scroll to "Static website hosting"
3. Click "Edit"
4. Select "Disable"
5. Save changes


#### B. Enable Block Public Access (Security):
1. Go to S3 Bucket created above **Permissions**
2. Click "Edit" on "Block public access"
3. Check all boxes to block public access:
   - Block all public access
   - Block public access to buckets and objects granted through new ACLs
   - Block public access to buckets and objects granted through any ACLs
   - Block public access to buckets and objects granted through new public bucket or access point policies
   - Block public and cross-account access to buckets and objects through any public bucket or access point policies
4. Save changes



### Step 7: Create Origin Access Control (OAC)
1. Go to CloudFront Console (https://us-east-1.console.aws.amazon.com/cloudfront/v4/home#)
2. In the left sidebar under **Security** category, click **"Origin access"**
3. Click **"Create control setting"**
4. Configure:
   - Name: *your_oac_name*
   - Description: *description  of the oac*
   - Signing behavior: **Sign requests (recommended)**
   - **Uncheck** Do not override authorization header
   - Origin type: **S3**
5. Click "Create"



### Step 8: Update CloudFront Distribution
#### A. Update Origin Configuration:
1. Go to your CloudFront Distributions 
2. Select your distribution
3. Go to **"Origins"** tab
4. Select your origin and click **"Edit"**
5. Update these settings:
   - Origin domain: **your_s3_bucket_name**
   - Origin path: **Leave empty**
   - Origin access: **"Origin access control settings (recommended)"**
   - Origin access control: Select **(the one you just created)**
6. Copy the S3 Policy by clicking **Copy Policy** (Will be used in the following steps)
5. Click "Save changes"


#### B. Configure Default Root Object:
1. In your distribution, go to **"General"** tab
2. Click **"Edit"**
3. Set **Default root object**: **index.html**
4. Save changes


### Step 9: Update S3 Bucket Policy
Replace the current bucket policy with this secure OAC policy:
1. Go to S3 Bucket created above **Permissions** tab. 
2. Scroll to **"Bucket policy"**
3. Click **"Edit"**
4. Paste in the Policy copied above. 
5. Paste the policy and **save**


## Step 10: Test Your Website
1. Wait 2-3 minutes for CloudFront to cache the files
2. Visit your CloudFront domain:
   - `https://your-cloudfront-domain.cloudfront.net/` by copying the CloudFront **Distribution domain name** 
3. Should see your website with `index.html` as the homepage


## Key items to verify
1. Ensure your **index.html** file exists in the**root**of your bucket.
2. Verify object **permissions are set correctly** from **Step 8, number 6**
3. Wait for Deployment:
   - CloudFront changes take 5-15 minutes to deploy
   - Check distribution status shows "Deployed"
4. Once deployed, copy the CloudFront **Distribution domain name** 
```bash
   - `https://your-cloudfront-domain.cloudfront.net/`
```






## Part 3: Update with index-2.html → index.html (Later)

When ready to update your site with the renamed file:

### Step 1: Rename the File

Locally, rename `index-2.html` to `index.html`:


### Step 2: Re-upload to S3
1. Upload the new **index.html** to the S3 bucket. 


### Step 3: Invalidate CloudFront Cache

CloudFront caches files for 24 hours by default. To make changes take effect immediately, create an invalidation:

#### Via AWS Management Console:

1. Go to **CloudFront** → **Distributions**
2. Select your distribution
3. Go to **Invalidations** tab
4. Click **Create invalidation**
5. Enter paths to invalidate:
   - `/*` (to invalidate everything)
   - Or specific paths: `/index.html`, `/assets/*`
6. Click **Create invalidation**
7. Wait for status to change to "Completed" (usually 1-5 minutes)

### Step 4: Verify Updates
After invalidation completes:
1. Visit the `https://d123abc.cloudfront.net` CloudFront **Distribution domain name** 
2. Hard refresh (Ctrl+Shift+R on Windows, Cmd+Shift+R on Mac)
3. Should see the updated content


## Cost Considerations

- **S3 Storage:** $0.023 per GB/month (first 50 TB)
- **CloudFront Bandwidth:** $0.085 per GB (varies by region)
- **CloudFront Requests:** $0.0075 per 10,000 requests
- **CloudFront Invalidations:** Free for first 3,000/month

---

## Best Practices

1. **Always use CloudFront** instead of direct S3 URLs for:
   - Better performance (content delivered from edge locations)
   - HTTPS/SSL by default
   - DDoS protection

2. **Set appropriate cache headers:**
   - Long cache for images/assets (e.g., 1 year)
   - Short cache for HTML (e.g., 1 hour)

3. **Use invalidations sparingly:**
   - Every invalidation request costs money after 3,000/month
   - Plan updates to minimize invalidation paths

4. **Enable versioning** on S3 bucket for disaster recovery

5. **Use IAM policies** to limit who can upload/modify files

---

## Next Steps

- **Custom Domain:** Use Route 53 or your registrar to point `yoursite.com` to CloudFront
- **SSL Certificate:** CloudFront provides free SSL; request a certificate in ACM
- **Logging:** Enable CloudFront and S3 logging for analytics
- **Performance:** Analyze CloudFront metrics in CloudWatch

---

## Support & Resources

- [AWS S3 Documentation](https://docs.aws.amazon.com/s3/)
- [CloudFront Documentation](https://docs.aws.amazon.com/cloudfront/)
- [AWS CLI Reference](https://docs.aws.amazon.com/cli/latest/)
- [CloudFront Pricing](https://aws.amazon.com/cloudfront/pricing/)
