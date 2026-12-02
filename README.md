# llm-archives

### Instructions

Click the "Use this template" button for this repository and choose "Create a new repository". You can give it the same name (llm-archives).

Once it's ready, go to [Groq](https://console.groq.com/keys) and follow the directions to get an API key. You'll need to login (or create an account if you don't have one).

Copy the API key value and then click on the Settings of your GitHub repository and click on "Secrets and variables" on the left side, then choose "Codespaces"

Click the green "New Repository Secret" button and paste your API Key into the "Secret" box, then put GROQ_API_KEY in the Name box above it. Click "Add Secret" and click on the name of the repository to return to the main page.

From there, click the green "Code" button and create a new Codespace in the Codespaces tab.

In the Terminal type the following: pip install requests groq beautifulsoup4 feedparser and hit enter.

Then type: python get_stories.py

You should see a file called maryland_matters_posts.json appear. Let's look at it. It contains some details of recent Maryland Matters stories.

Back in the Terminal, type: python entity_extraction.py and watch the output.

After completing this assignment, I was a little lost at first. I followed along with what my professor explained, I got messed up after the API KEY installation but recovered soundly afterwards. It was a fun experience overall, I was panicking a bit more just because I wanted to understand how to properly get the assignment done. After getting the code to work and extract the necessary information from an article of my choosing, I was pleased with the result. The exraction neatly organized the contents of the article with the following categories: Organizations, Places and people. I was happy with my result because I was trying my hardest to get this thing done. On a side note, I realized that I could use this for one of my project ideas regarding AI in my newsroom. For NPR, I wanted to design a transscription tool that did the same thing that the assignment asked of me, but with podcast episodes. With the tool, it would allow readers or listeners more freedom to take in what they want (content terms)