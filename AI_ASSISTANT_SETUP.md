# AI Assistant Setup Guide

## Overview
The CODE Student Portal now includes a fully functional AI Study Assistant powered by Google's Gemini AI. Students can ask questions, get homework help, and receive study guidance.

## Setup Instructions

### 1. Get Your Gemini API Key
1. Visit [Google AI Studio](https://makersuite.google.com/app/apikey)
2. Sign in with your Google account
3. Click "Create API Key"
4. Copy the generated API key

### 2. Configure the AI Assistant
1. Open the CODE Student Portal dashboard
2. Click the "AI Assistant" button in the sidebar
3. On first use, you'll see a setup message
4. Paste your Gemini API key in the input field
5. Click "Save Key"

**Note:** Your API key is stored securely in your browser's local storage and never sent anywhere except to Google's Gemini API.

## Features

### ✅ What's Included
- **Real-time AI Responses**: Powered by Google Gemini Pro (free model)
- **Academic Context**: AI understands CODE's courses and curriculum
- **Study Support**: Help with homework, concepts, and study strategies
- **Chat History**: Last 50 messages saved in browser
- **Loading Indicators**: Visual feedback while AI processes requests
- **Error Handling**: Clear messages for API issues or quota limits

### 💬 Quick Questions
The AI Assistant includes preset quick questions:
- "Explain data structures"
- "Help with my homework"
- "Best study habits?"

### 🎯 AI Capabilities
The AI assistant can help with:
- Explaining complex concepts
- Homework guidance and problem-solving
- Study tips and strategies
- Course-specific questions
- Academic planning advice

## Technical Details

### API Integration

- **Model**: `gemini-2.5-flash` (Google's latest free AI model)
- **API Method**: Direct REST API calls (no SDK required)
- **Endpoint**: `https://generativelanguage.googleapis.com/v1/models/gemini-2.5-flash:generateContent`
- **Context**: Pre-configured with CODE institution details
- **Rate Limits**: Subject to Google's free tier limits


### Context Provided to AI
The AI is aware of:
- CODE (NIIT Authorized Training Institute)
- Courses: Software Engineering, Data Structures, Web Development, Network Infrastructure, Cybersecurity, Graphic Design
- Instructor: Mr. Zishan
- Campus locations: Eastern (19 A Wellington) and Western (36 Main Motor Road)

### Privacy & Security
- API key stored locally in browser only
- No data sent to CODE servers
- Chat history stored locally (not shared)
- Messages sent directly to Google's Gemini API

## Troubleshooting

### "Please set up your Gemini API key"
- You haven't configured an API key yet
- Follow the setup instructions above

### "Please check your API key is valid"
- The API key may be incorrect or expired
- Get a new key from Google AI Studio
- Type any message to see the setup prompt again

### "The API quota has been exceeded"
- You've reached the free tier limit
- Wait for the quota to reset (usually 24 hours)
- Consider upgrading to a paid Google Cloud plan

### "I'm having trouble connecting right now"
- Check your internet connection
- Verify the Gemini API status
- Try again in a few moments

## Resetting API Key

If you need to change your API key:
1. Open browser developer tools (F12)
2. Go to "Application" > "Local Storage"
3. Find `geminiApiKey` and delete it
4. Refresh the page
5. Enter your new API key when prompted

## Free Tier Limits

Google's Gemini Pro free tier includes:
- 60 requests per minute
- 1,500 requests per day
- No cost for usage within limits

For classroom use, these limits are typically sufficient. Monitor usage if multiple students share the same API key.

## Best Practices

### For Students
- Be specific with your questions
- Provide context for homework help
- Use quick questions for common topics
- Check chat history before asking repeat questions

### For Instructors
- Consider creating a shared class API key
- Monitor usage to stay within free limits
- Encourage students to use AI for learning, not copying
- Review AI responses for accuracy

## Future Enhancements

Potential improvements:
- Multi-turn conversations with memory
- File upload support (images, PDFs)
- Voice input/output
- Integration with course materials
- Personalized learning recommendations

## Support

For technical issues:
- Check browser console for errors (F12)
- Verify Gemini CDN is loading
- Test API key at [Google AI Studio](https://aistudio.google.com)
- Contact CODE IT support

---

**Last Updated**: November 7, 2025  
**Version**: 1.0  
**Powered by**: Google Gemini Pro
