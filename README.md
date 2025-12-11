ProGallery is a Flask-based web application that allows users to create and manage personal image galleries using Google Cloud services. The project integrates Firebase Authentication, Google Cloud Datastore, and Google Cloud Storage to provide secure login, gallery creation, image uploads, duplicate detection, and real-time image previewing.

Users can:

Log in using Firebase Authentication

Create, edit, and delete galleries

Upload images (PNG, JPG, JPEG) to Google Cloud Storage

View all images within each gallery

Automatically detect and highlight duplicate images using SHA-1 hashing

Manage galleries and images through a clean, dynamic interface

The backend stores user profiles, gallery metadata, and image records in Google Cloud Datastore while uploaded images are stored in Google Cloud Storage buckets.

The application provides full CRUD functionality for galleries and images, ensuring that users can securely organize their photos in the cloud.
