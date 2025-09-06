# AWS Serverless Image Processing Pipeline

Automated thumbnail generation system using AWS Lambda and S3. Processes images instantly when uploaded, creating multiple thumbnail sizes without server management.

## 📺 Demo Video

[![AWS Serverless Image Processing Demo](https://img.shields.io/badge/▶️-Watch%20Demo-red?style=for-the-badge)](https://drive.google.com/file/d/1FkvTm03rw1jrzfP5VmR6N6DjgkbZdPOo/view?usp=sharing)

*Complete system walkthrough - from image upload to automatic thumbnail generation*

## 🚀 Features

- ⚡ **Instant Processing** - Images processed within seconds of upload
- 📐 **Multiple Thumbnails** - Generates 150x150, 300x300, and 800x600 sizes  
- 💰 **Cost Efficient** - Pay only when processing (Free Tier compatible)
- 🔒 **Secure** - Least privilege IAM policies
- 🌍 **Auto-Scalable** - Handles unlimited concurrent uploads


**Flow:**
1. User uploads image to S3 upload bucket
2. S3 automatically triggers Lambda function
3. Lambda downloads image and processes with PIL
4. Three thumbnail sizes generated (150x150, 300x300, 800x600)
5. Processed images saved to output S3 bucket

## 🛠️ Tech Stack

- **AWS Lambda** (Python 3.12)
- **Amazon S3** (Storage)
- **PIL/Pillow** (Image processing)
- **CloudWatch** (Monitoring)


## 🚀 Quick Setup

1. **Create S3 Buckets**
   - Upload bucket: `your-image-upload-bucket`
   - Processed bucket: `your-image-processed-bucket`

2. **Deploy Lambda**
   - Runtime: Python 3.12
   - Memory: 512 MB
   - Timeout: 60 seconds
   - Add PIL layer: `arn:aws:lambda:us-east-1:770693421928:layer:Klayers-p312-pillow:1`

3. **Configure Trigger**
   - S3 event: All object create events
   - Source bucket: Upload bucket

4. **Set Permissions**
   - S3 read access to upload bucket
   - S3 write access to processed bucket

## 📊 Performance

- **Processing Time**: 2-5 seconds per image
- **Cost**: $0/month (Free Tier)
- **Scalability**: 1,000+ concurrent executions
- **Formats**: JPG, PNG, GIF, BMP

## 🎯 Use Cases

- E-commerce product images
- Social media profile pictures
- Blog post thumbnails
- Mobile app image optimization
- Content management systems

---
