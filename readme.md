JARVIS — Personal AI Desktop Assistant
A customizable, voice-enabled desktop AI assistant inspired by Mark LVII by FatihMakes. This repository is my personalized fork, where I experiment with the assistant's voice, identity, interface, and everyday desktop-assistant experience.
Attribution: The underlying assistant, architecture, and many features originate from the upstream Mark LVII project. This repository is a customized fork, not a claim of original authorship of the upstream code. Please retain the upstream attribution and license notices when sharing or modifying this project.

Overview
JARVIS is designed to make desktop interaction more natural through voice and conversational AI. Depending on the selected engine, configuration, operating system, and permissions, it can listen, respond with speech, use tools, work with files, search the web, and perform supported desktop actions.

The project can use Gemini Live or a configurable speech-to-text, language-model, and text-to-speech pipeline. Local and hosted providers are available through the provider configuration; capabilities vary by provider.
Features
Voice-first interaction
- Real-time voice conversation with the configured AI engine.
- Assistant name, voice, and visual preferences can be customized in the interface.
- Push-to-talk and optional local wake-word detection.
- Audio-device selection for microphone and speakers.
- Voice options depend on the active engine and installed/configured providers.
AI and productivity
- Web search and research workflows.
- Read, summarize, and answer questions about supported local files.
- Persistent memory stored locally, with controls to review and remove saved information.
- Background tasks, task checkpoints, and generated Markdown reports.
- Routines, reminders, and quiet hours.
Desktop assistant capabilities
- Launch applications and interact with supported desktop controls.
- Browser navigation and supported system settings.
- Optional integrations through actions and plugins.
- Confirmation before selected irreversible actions, plus undo for supported operations.
- A HUD with assistant status, visual feedback, and system information.
Tool availability is platform- and permission-dependent. For example, screen capture, keyboard/mouse control, and window management may require operating-system permissions. Some features are limited on Wayland sessions.

My Customization
This fork is where I maintain my own JARVIS configuration and changes. My current customization focus includes:
- Personalizing the assistant's name and personality.
- Exploring a female-sounding voice and adjusting voice settings where the selected engine supports it.
- Making the interface and assistant experience fit my workflow.
Only changes that are actually implemented in this repository should be described as completed. Provider voice choices and controls can differ between Gemini, local speech engines, and third-party services.
Tech Stack
The upstream project uses a Python desktop application with components that include:
- Python for the application and assistant logic.
- PyQt for the desktop interface and HUD.
- Gemini Live API as one supported real-time AI engine.
- HTTP-compatible model providers for supported local or hosted LLMs.
- Whisper / faster-whisper for optional local speech recognition.
- Piper TTS, system voices, or configured third-party speech services for speech output.
- Actions and plugins for extending assistant capabilities.
The exact dependencies depend on which providers and optional features are enabled.
Requirements
Requirement	Details
Operating system	Windows 10/11, macOS, or Linux; support depends on the feature and desktop session
Python	Python 3.11, 3.12, or 3.13, as specified by the upstream project
Microphone	Required for voice input
Speakers or headphones	Required for spoken responses
API key	A Gemini API key is required when using the Gemini engine; local configurations may not need one
GPU	Not required for the standard desktop experience; optional local models may benefit from suitable hardware


Platform notes
- Windows: Allow microphone access and any requested firewall permissions. Desktop-control features may require additional OS permissions or configuration.
- macOS: Grant Accessibility and Screen Recording permissions for the related desktop-control and visual features.
- Linux: X11 supports more desktop-control features. Wayland restricts some cross-application input, capture, and window-control operations. Availability varies by desktop environment.
Installation and Setup
1. Clone your GitHub repository
Replace the placeholders with your GitHub username and repository name:
git clone https://github.com/<your-username>/<your-repository>.git
cd <your-repository>
2. Set up the environment
Use a supported Python version, then run the project setup script:
python setup.py
The upstream setup script installs the dependencies selected for your operating system. Manual installation using the requirements file may also be available:
pip install -r requirements.txt
3. Configure the AI provider
On first launch, configure the API key and provider settings through the application. The upstream project stores configuration under config/; its API-key configuration file is intended to remain local and should not be committed to GitHub.

For Gemini, create an API key through Google AI Studio and enter it in the application's configuration flow.
4. Run JARVIS
python main.py
5. Customize the voice
Open the assistant's settings and use the voice/provider controls available for the selected engine. Choose a voice, use the available test control, and save/apply the setting if the interface asks you to. Not every engine exposes the same voice options; a voice offered by one provider may not be available through another.
Project Structure
The upstream project is organized into these main areas. Your local checkout may differ as you make changes:
.
├── main.py          # Application entry point and assistant session
├── ui.py            # Main UI compatibility layer
├── gui/             # HUD, widgets, themes, overlays, and provider panel
├── actions/         # Built-in assistant actions
├── plugins/         # Optional integrations and extensions
├── agents/          # Background-agent instruction files
├── core/            # Assistant logic, tasks, research, memory, and safety controls
├── providers/       # Optional AI, speech-to-text, and text-to-speech providers
├── dashboard/       # Optional remote dashboard
├── memory/          # Local memory and task data
├── config/          # Local configuration and credentials
├── reports/         # Generated task reports
├── setup.py         # Environment setup
└── requirements.txt # Python dependencies
Privacy and Security
- Treat API keys and provider credentials as passwords.
- Keep local configuration, memory, certificates, and personal task data out of public Git repositories.
- Review .gitignore before your first push. Never commit config/api_keys.json, personal memory files, generated certificates, or other secrets.
- When using a hosted AI provider, the data sent to that provider is subject to that provider's policies. With a fully local configuration, some processing can remain on your machine, depending on the features and integrations enabled.
- Review permissions before enabling desktop-control, messaging, or other actions that can affect your computer or accounts.
If an API key has ever been pushed to a public repository, revoke it and create a new one. Deleting the file in a later commit does not remove the key from Git history.
Upstream Project and Credits
This project is based on Mark LVII by FatihMakes:
- Upstream repository: FatihMakes/Mark-LVII
- Creator's YouTube: @FatihMakes
The upstream README describes the original feature set, architecture, dependencies, and platform-specific behavior. Please refer to it for authoritative upstream documentation and updates.
License
The upstream project states that it is licensed under Creative Commons Attribution-NonCommercial 4.0 International (CC BY-NC 4.0). This customized fork retains that upstream licensing context. Review the repository's included LICENSE file and upstream terms before redistributing or using the project commercially.
Maintained by Sumith R. This repository is my personal JARVIS customization project. Contributions and suggestions are welcome, especially around voice customization, usability, and desktop-assistant workflows.