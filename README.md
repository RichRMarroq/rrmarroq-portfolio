# My Professional Portfolio Website #

## Background ##

After receiving my AWS Certified Cloud Practitioner certification, I felt more than ready to start tackling simple projects using AWS. I have never created or hosted a website before and felt that a portfolio for all my Projects (current & future) would be a great place to start. The focus of this project is to become more comfortable with AWS tools and become comfortable with Solution Design. The website itself will be basic as I am not looking to practice my HTML at the moment.

## Goals ##

### Short Term ###

| Goal | Date Completed |
|:----:|:--------------:|
| Simple Website accessible from S3 Bucket | 07/16/2026 |
| Purchase a domain name | |
| Format the Project Page to show all Public GitHub Repos | | 

### Long Term ###

| Goal | Date Completed |
|:----:|:--------------:|
| Develop a contact form on the website using Amazon SES |  |
| Integrate GitHub into the workflow to allow changes to the site files to quickly sync | |
| Add in a Wordpress style blog with User creation/notifications | |


## Services Used ##

- S3
- IAM
- CloudFront

## Phases ##

### Phase 1 - S3 Static Website Hosting ###

**Success Criteria**: Be able to access the "website" home page using the S3 Bucket public URL.

**URL**: 

#### Notes: ####

- Website will be basic with 5 main pages, Home, About Me, Projects, Resume, Contact. 
- Will use Bootstrap 5 to handle CSS. 
- Setup IAM role as "PortfolioAdmin" to manage the services for this site. Role will have:
    - AmazonS3FullAccess
    - CloudFrontFullAccess //Needed to host static site with higher performance. 

### Phase 2 - Deploy using a CDN (CloudFront)

**Success Criteria**: Setup a CDN that uses the static S3 to host 

**URL:** d2b7u2pkg9j8rh.cloudfront.net

#### Notes: ####
    - 

### Phase 3 - Cleanup website

**Success Criteria**: Apply boostrap 5 CSS theming and create an initial layout for a dashboard page.

#### Notes: ####

    - Found a theme "Lux" that I like: https://cdn.jsdelivr.net/npm/bootswatch@5.3.8/dist/lux/bootstrap.min.css
    - Taking lots of inspiration from: https://diogotc.com/
    - Found that my CDN was caching my index.html too well. Added in an invalidation on /* while still developing the website and will create a more refined invalidation list for actual data that will be updating more frequently.
