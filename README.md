# Livestream App - User Documentation

## Overview
The Livestream App is a full-stack application that allows users to view RTSP livestreams with custom overlay management. Users can add text overlays, position them on the video, and manage their properties through an intuitive web interface.

## Features
- **RTSP Stream Playback**: View live video streams from RTSP URLs
- **Overlay Management**: Add, edit, and delete custom text overlays
- **Real-time Positioning**: Position overlays anywhere on the video
- **Customizable Styling**: Adjust font size, color, and thickness
- **CRUD Operations**: Full create, read, update, delete functionality for overlays

## Prerequisites

### System Requirements
- Python 3.8 or higher
- Node.js 16 or higher
- MongoDB 4.4 or higher
- FFmpeg (for video processing)

### Software Installation
1. **Python**: Download from [python.org](https://python.org)
2. **Node.js**: Download from [nodejs.org](https://nodejs.org)
3. **MongoDB**: Download from [mongodb.com](https://mongodb.com)
4. **FFmpeg**: Download from [ffmpeg.org](https://ffmpeg.org)

## Installation

### 1. Clone the Repository
`ash
git clone <repository-url>
cd livestream-app
`

### 2. Backend Setup (Flask)
`ash
# Install Python dependencies
pip install -r requirements.txt

# Set up environment variables
cp .env.example .env
# Edit .env file with your MongoDB connection string
`

### 3. Frontend Setup (React)
`ash
cd frontend
npm install
`

### 4. Database Setup
`ash
# Start MongoDB service
# On Windows: Start MongoDB service from Services
# On macOS: brew services start mongodb-community
# On Linux: sudo systemctl start mongod
`

## Running the Application

### 1. Start the Backend
`ash
# From the root directory
python app.py
`
The Flask server will start on http://localhost:5000

### 2. Start the Frontend
`ash
# From the frontend directory
cd frontend
npm start
`
The React app will start on http://localhost:3000

### 3. Access the Application
Open your browser and navigate to http://localhost:3000

## Usage Guide

### Starting a Stream

1. **Enter RTSP URL**: In the "Stream Controls" section, enter a valid RTSP URL
   - Example: 
tsp://wowzaec2demo.streamlock.net/vod/mp4:BigBuckBunny_115k.mov
   - Example: 
tsp://freja.hiof.no:1935/rtplive/definst/hessdalen02.stream

2. **Click "Start Stream"**: The video will begin playing in the main video player

3. **Stream Controls**: Use the video player's built-in controls for play/pause/volume

### Managing Overlays

#### Creating an Overlay
1. Click the **"+ Add Overlay"** button in the Overlay Management section
2. Fill in the overlay form:
   - **Type**: Select "Text" or "Image"
   - **Content**: Enter the text to display
   - **Position**: Set X and Y coordinates (in pixels)
   - **Size**: Set width and height
   - **Color**: Set RGB color values (0-255)
   - **Font Scale**: Adjust text size (0.1-5.0)
   - **Thickness**: Set text boldness (1-10)
   - **Visible**: Toggle overlay visibility
3. Click **"Create"** to save the overlay

#### Editing an Overlay
1. Find the overlay in the "Current Overlays" list
2. Click the **"Edit"** button
3. Modify the properties as needed
4. Click **"Update"** to save changes

#### Deleting an Overlay
1. Find the overlay in the "Current Overlays" list
2. Click the **"Delete"** button
3. Confirm the deletion in the popup dialog

### Overlay Positioning

- **X Position**: Horizontal position from the left edge of the video
- **Y Position**: Vertical position from the top edge of the video
- **Size**: Width and height of the overlay area
- **Real-time Preview**: Overlays appear immediately on the video stream

### Troubleshooting

#### Common Issues

**Stream Not Playing**
- Verify the RTSP URL is correct and accessible
- Check if the stream requires authentication
- Ensure FFmpeg is properly installed
- Check browser console for errors

**Overlays Not Appearing**
- Verify overlay is set to "Visible"
- Check position coordinates are within video bounds
- Ensure content is not empty
- Check browser console for JavaScript errors

**Database Connection Issues**
- Verify MongoDB is running
- Check connection string in .env file
- Ensure MongoDB is accessible on the specified port

#### Performance Tips

1. **Stream Quality**: Lower resolution streams perform better
2. **Overlay Count**: Limit the number of active overlays
3. **Browser**: Use Chrome or Firefox for best performance
4. **Network**: Ensure stable internet connection for RTSP streams

## Sample RTSP URLs for Testing

### Public Test Streams
`
rtsp://wowzaec2demo.streamlock.net/vod/mp4:BigBuckBunny_115k.mov
rtsp://freja.hiof.no:1935/rtplive/definst/hessdalen02.stream
rtsp://rtsp.me/play/your-stream-id
`

### Creating Your Own RTSP Stream
1. Use services like **RTSP.me** or **StreamLock**
2. Upload a video file or use a webcam
3. Get the provided RTSP URL
4. Use the URL in the application

## API Integration

The application provides a REST API for programmatic access:

- **Base URL**: http://localhost:5000/api
- **Documentation**: See API_DOCUMENTATION.md
- **Endpoints**: Overlay CRUD operations and stream control

### Example API Usage
`javascript
// Create an overlay
fetch('/api/overlays', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({
    type: 'text',
    content: 'Live Stream',
    position: { x: 10, y: 20 },
    color: [255, 255, 255]
  })
});
`

## Development

### Project Structure
`
livestream-app/
â”œâ”€â”€ app.py                 # Flask backend
â”œâ”€â”€ requirements.txt      # Python dependencies
â”œâ”€â”€ .env                  # Environment variables
â”œâ”€â”€ frontend/             # React frontend
â”‚   â”œâ”€â”€ src/
â”‚   â”‚   â”œâ”€â”€ components/   # React components
â”‚   â”‚   â”œâ”€â”€ App.js        # Main app component
â”‚   â”‚   â””â”€â”€ index.js      # Entry point
â”‚   â””â”€â”€ package.json      # Node dependencies
â”œâ”€â”€ API_DOCUMENTATION.md  # API reference
â””â”€â”€ README.md            # This file
`

### Adding New Features
1. Backend: Add new endpoints in pp.py
2. Frontend: Create new components in src/components/
3. Database: Update MongoDB schema as needed
4. Documentation: Update API and user docs

## Support

For issues and questions:
1. Check the troubleshooting section above
2. Review the API documentation
3. Check browser console for errors
4. Verify all dependencies are installed correctly

## License

This project is open source. Please refer to the LICENSE file for details.
