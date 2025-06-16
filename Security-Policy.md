# Security Policy

> [!NOTE]
> I'm a solo developer, and this is NOT a legal document.  
> I just want to provide a bit of transparency to users.

Using third-party scripts means you trust that the script’s developer hasn’t inserted malicious functionality into the code and has secured it against attackers trying to do the same. You should never run code you don't trust.

## What I'm doing to ensure this is safe for users:

1. This is an [open-source][about-oss] project, it can be audited by anyone.
1. It is officially distributed via [GreasyFork][greasyfork-url] and [OpenUserJS][openuserjs-url], so it can be independently audited, and reviewed.
   - I cannot edit or remove reviews there.
   - You can see here [they actively moderate][greasyfork-moderation] and remove mallicious scripts.
   - You can see all previous versions there.
1. Undiscord will NOT use external dependencies or dynamically download scripts or make external requests.  
   It will only call the official Discord's API for the necessary core functionality.
1. Undiscord will NEVER collect or transmit any personal data.
1. No code obfuscation.
1. Inform users of the potential risks involved.
1. I will make sure I have good security habits regarding this GitHub account.
1. Lastly, I [@victornpb](https://github.com/victornpb) will never accept or add malicious commits into [THIS][this-repo] repository.  
  (Be aware I have no control over forks from other users)

That said, you still have the final responsibility of what you run on your computer. [Disclaimer](#DISCLAIMER)

## Note about Forks
This project is [open-source][about-oss], which means that anyone can make copies of this project ([called forks][about-forks]), and make their own changes.  
While I have full control over what goes into [this repository][this-repo], I DON'T have any control over [forks of this project][forks].

That means the terms above ONLY apply if you're using the [original Undiscord][this-repo].  

- When using a fork, make sure to check their code, and only use it if you trust the author of that copy/fork.

  [about-oss]: https://google.com/search?q=what+is+Open-source+software
  [about-forks]: https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/working-with-forks/about-forks
  [this-repo]: https://github.com/victornpb/undiscord
  [forks]: https://github.com/victornpb/undiscord/network/members
  [greasyfork-url]: <https://greasyfork.org/en/scripts/406540-undiscord-delete-all-messages-in-a-discord-channel-or-dm-bulk-deletion> "Get Undiscord from GreasyFork"
  [greasyfork-moderation]: https://greasyfork.org/en/moderator_actions "GreasyFork Moderator actions Log"
  [openuserjs-url]: <https://openuserjs.org/scripts/victornpb/Undiscord_-_Delete_all_messages_in_a_Discord_channel_or_DM_(Bulk_deletion)> "Get Undiscord from OpenUserJS"

