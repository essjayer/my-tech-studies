# my-tech-studies
A portfolio showcasing my technical problem-solving skills and resolutions
#My Technical Portfolio
Welcome to my portfolio! Here are a few examples of technical problems I've solved.

##Issue #1 
Issue: System Performance Degradation Over Time

Symptoms: Significant latency and slowdown occurs after 4-6 hours of continuous use.

Workaround: System restart temporarily resolves issue

Usage Pattern:
1. Single browser with 4 tabs (including Spotify web player)
2. Adobe applications running in the background
3. No abnormal thermal activity or fan noise

Suspected Causes:
1. Memory leak in browser processes or Adobe background services
2. Resource accumulation from long-running sessions
3. Potential memory management issues with specific applications.

Troubleshooting Steps Taken
1. Ruled out thermal throttling (normal temperatures observed)
2. Identified Spotify web player as potential resource hog vs. desktop app
3. Suspected RAM exhaustion from browser tabs + Adobe suite

Solution
Spotify web player was the cause of this problem. Once the app was downloaded, user monitored CPU usage on daily basis and is no longer experiencing latency. 
