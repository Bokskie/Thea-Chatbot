# PLAN: Make Bokskie.AI Always Address "Thea"

## Information Gathered:
- This is a PWA chatbot called "Bokskie.AI" created by JZ for exclusive use by Thea
- Currently, many responses don't mention "Thea" by name
- The project has multiple response systems:
  1. RESPONSES database (greetings, jokes, etc.)
  2. TRANSLATIONS (welcome messages)
  3. KNOWLEDGE_BASE (facts, quotes, compliments, advice)
  4. generateSmartResponse() function
  5. Quick action functions (sendCompliment, sendAdvice, etc.)

## Plan:
Update ALL response functions and databases to always include "Thea" in the response to make her feel the chatbot is specifically talking to HER.

### File to Edit: script.js

#### Step 1: Update RESPONSES database (lines ~180-280)
- All greeting responses → Start with "Hey Thea!" or "Hi Thea!"
- All howAreYou responses → Include "Thea" 
- All identity responses → Emphasize made for Thea
- All thanks, goodbye, love, motivation, default → Start with "Thea,"

#### Step 2: Update KNOWLEDGE_BASE
- All facts → Start with "Thea, did you know..."
- All quotes → Add "Thea," prefix
- All compliments → Already personalized but ensure
- All advice → Start with "Thea,"

#### Step 3: Update generateSmartResponse() function
- All conditional responses → Add "Thea," prefix
- Make sure every response path includes "Thea"

#### Step 4: Update Quick Action Functions
- sendCompliment() → Add "Thea," prefix
- sendAdvice() → Add "Thea," prefix  
- sendMessageFromSidebar() → Add "Thea," prefix

#### Step 5: Update TRANSLATIONS
- Ensure welcome messages mention Thea properly
- Update birthday message personalization

## Dependent Files:
- script.js (main chatbot logic - only file needed)

## Followup Steps:
1. Test by chatting with the bot
2. Verify all responses include "Thea"
