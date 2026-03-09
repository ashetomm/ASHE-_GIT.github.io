# ASHE-_GIT.github.io
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>My Song Videos</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        
        body {
            font-family: Arial, sans-serif;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            min-height: 100vh;
            padding: 20px;
        }
        
        .container {
            max-width: 1000px;
            margin: 0 auto;
        }
        
        h1 {
            text-align: center;
            color: white;
            margin-bottom: 40px;
            font-size: 2.5em;
        }
        
        .videos-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(400px, 1fr));
            gap: 30px;
        }
        
        .video-card {
            background: white;
            border-radius: 10px;
            overflow: hidden;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.3);
            transition: transform 0.3s ease;
        }
        
        .video-card:hover {
            transform: translateY(-5px);
        }
        
        .video-card h2 {
            padding: 15px;
            color: #333;
            font-size: 1.2em;
            border-bottom: 2px solid #667eea;
        }
        
        .video-card iframe {
            width: 100%;
            height: 300px;
            border: none;
        }
    </style>
</head>
<body>
    <div class="container">
        <h1>🎵 My Song Videos</h1>
        
        <div class="videos-grid">
            <!-- Video 1 -->
            <div class="video-card">
                <h2>Song Title 1</h2>
                <iframe 
                    src="https://drive.google.com/file/d/YOUR_FILE_ID_1/preview" 
                    allow="autoplay">
                </iframe>
            </div>
            
            <!-- Video 2 -->
            <div class="video-card">
                <h2>Song Title 2</h2>
                <iframe 
                    src="https://drive.google.com/file/d/YOUR_FILE_ID_2/preview" 
                    allow="autoplay">
                </iframe>
            </div>
            
            <!-- Video 3 -->
            <div class="video-card">
                <h2>Song Title 3</h2>
                <iframe 
                    src="https://drive.google.com/file/d/YOUR_FILE_ID_3/preview" 
                    allow="autoplay">
                </iframe>
            </div>
        </div>
    </div>
</body>
</html>
