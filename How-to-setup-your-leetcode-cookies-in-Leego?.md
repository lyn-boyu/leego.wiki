### Setting Up Cookies (Recommended Method)

1. Open Chrome/Edge and go to [leetcode.com](https://leetcode.com)
2. Log in to your LeetCode account
3. Open DevTools:
   - Press `F12` or
   - Right-click anywhere and select "Inspect"
4. In DevTools:
   - Select the "Network" tab
   - Check "XHR" filter
   - Click any button on leetcode.com (e.g., click your profile)
5. In the Network panel:
   - Click any request to leetcode.com
   - In the request details, find "Headers" tab
   - Scroll to find "Cookie:" under "Request Headers"
   - Copy the entire cookie string (starts with `cf_clearance=` or `__cfduid=` and ends with `_gat=1`)

<img width="1460" alt="image" src="https://github.com/user-attachments/assets/25c5b040-806d-4d7b-a814-6fd319732677" />
