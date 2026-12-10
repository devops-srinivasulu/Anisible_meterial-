The Ansible file module (ansible.builtin.file) manages files, directories, symlinks, and their permissions directly from the command line without a playbook. [1] (/goto?url=CAEShwEBxCJF1yV_P77S3-MZHfoxYHjD-V9BYbwjukuCHmhVZ3QGdsByaPUxUCvGS9u8Qaq6ADXbZ3JGGkvkiTBYcxn9exxAxn6h0I4brihoZaM6ZOlBTkhEnD2qYNDFTaFxDIfV4P-Fi8yXbV6-Z4VRktBKezC4K-A6OewsCsNey7UakFmV_JXWcrc), [2] (/goto?url=CAESmQEBxCJF1924c25R3JKPBY6LdV3ALFNggGh17x7sToFzMhWWtDscYJ6-mX6xQvHal6Mbr65iXl19XxUq8etoopBMuowpunBnI5aHFCU1dslz-vDBycDQw05i2LgIFx53d6Ow2uGP2aEsdMYe0BDkMMWXV8vudCDsH0YenNbadU34zLFAx07qtihcgx0ROg4M7VIQLkrqs2HaV28)
Use the -m file flag along with -a to pass key-value arguments: [1] (/goto?url=CAESkQEBxCJF19P2w8c_WRKmuQ7Jbi6UxnWVDQx9MePo5kNGp8oI21SoFBp9o0W8GlCaeqLzTGv54d0gGE3AmvotXcnBKtc8YFsAjvc7F90s0wDy-Nw8nNpz0WsIe4BCi18YN9mIrlUhTHZ9PV5ctmVr4hq-3mEA03SP1e-94afmKzZs8XbbOiarYTwQhQNq_3grbXQv), [2] (/goto?url=CAESmQEBxCJF1924c25R3JKPBY6LdV3ALFNggGh17x7sToFzMhWWtDscYJ6-mX6xQvHal6Mbr65iXl19XxUq8etoopBMuowpunBnI5aHFCU1dslz-vDBycDQw05i2LgIFx53d6Ow2uGP2aEsdMYe0BDkMMWXV8vudCDsH0YenNbadU34zLFAx07qtihcgx0ROg4M7VIQLkrqs2HaV28)

Common Examples

• Create a directory. Use state=directory to create a folder (similar to mkdir -p):bash
ansible webservers -m file -a "path=/var/www/app state=directory mode=0755" -b
Use code with caution.
• Create an empty file. Use state=touch to create a file or update its timestamps:bash
ansible webservers -m file -a "path=/tmp/test.txt state=touch mode=0644"
Use code with caution.
• Change permissions and ownership. Modify existing files or folders by specifying owner, group, and mode:bash
ansible webservers -m file -a "path=/srv/app/config.yml owner=www-data group=www-data mode=0600" -b
Use code with caution.
• Create a symbolic link. Use state=link along with src (target) and path (link location):bash
ansible webservers -m file -a "src=/var/www/v1 path=/var/www/current state=link" -b
Use code with caution.
• Delete a file or directory. Use state=absent to remove a file or recursively delete a directory: [1] (/goto?url=CAESdQHEIkXXtl3ryl8crVI-YAEUCqHVOSZKbqMmuZ80CdnNYjF1DNWMRvHZX1Qi6c7ezuyhTs7e0vPf71LvWr54xEuJ7heF-ga-Hf2mh2ThLZIj14rqfGGPc8ItagsMQxZ0MXGNf2PD3Mj7O9MX4FvPhvarPePCDw), [2] (/goto?url=CAEShwEBxCJF1yV_P77S3-MZHfoxYHjD-V9BYbwjukuCHmhVZ3QGdsByaPUxUCvGS9u8Qaq6ADXbZ3JGGkvkiTBYcxn9exxAxn6h0I4brihoZaM6ZOlBTkhEnD2qYNDFTaFxDIfV4P-Fi8yXbV6-Z4VRktBKezC4K-A6OewsCsNey7UakFmV_JXWcrc), [3] (/goto?url=CAESkQEBxCJF19P2w8c_WRKmuQ7Jbi6UxnWVDQx9MePo5kNGp8oI21SoFBp9o0W8GlCaeqLzTGv54d0gGE3AmvotXcnBKtc8YFsAjvc7F90s0wDy-Nw8nNpz0WsIe4BCi18YN9mIrlUhTHZ9PV5ctmVr4hq-3mEA03SP1e-94afmKzZs8XbbOiarYTwQhQNq_3grbXQv)
bash
ansible webservers -m file -a "path=/tmp/old_logs state=absent" -b
Use code with caution.

Key Flags to Remember

• path (or dest). Both work interchangeably to specify the target file or folder on the remote host. [1] (/goto?url=CAEShwEBxCJF1yV_P77S3-MZHfoxYHjD-V9BYbwjukuCHmhVZ3QGdsByaPUxUCvGS9u8Qaq6ADXbZ3JGGkvkiTBYcxn9exxAxn6h0I4brihoZaM6ZOlBTkhEnD2qYNDFTaFxDIfV4P-Fi8yXbV6-Z4VRktBKezC4K-A6OewsCsNey7UakFmV_JXWcrc), [2] (/goto?url=CAESkQEBxCJF19P2w8c_WRKmuQ7Jbi6UxnWVDQx9MePo5kNGp8oI21SoFBp9o0W8GlCaeqLzTGv54d0gGE3AmvotXcnBKtc8YFsAjvc7F90s0wDy-Nw8nNpz0WsIe4BCi18YN9mIrlUhTHZ9PV5ctmVr4hq-3mEA03SP1e-94afmKzZs8XbbOiarYTwQhQNq_3grbXQv)
• -b (--become). Add this flag whenever modifying system paths or changing ownership to run the command with sudo privileges. [1] (/goto?url=CAESaQHEIkXXM2H6N5M-WPqlaclV6tflXR-j-oOpfF4NSTj3Ff8-n1xlaqtf8MWaimBrxDq6BOZr9qG0-aLLHdvAQOadUleS2jlf2TLVxnRyVBdQrfPCEEX6U-euc_ZeWYX4mKz320LiRZgHuA), [2] (/goto?url=CAESkQEBxCJF19P2w8c_WRKmuQ7Jbi6UxnWVDQx9MePo5kNGp8oI21SoFBp9o0W8GlCaeqLzTGv54d0gGE3AmvotXcnBKtc8YFsAjvc7F90s0wDy-Nw8nNpz0WsIe4BCi18YN9mIrlUhTHZ9PV5ctmVr4hq-3mEA03SP1e-94afmKzZs8XbbOiarYTwQhQNq_3grbXQv)
• recurse=yes. Add this argument when changing permissions or ownership across a directory and all its contents.
For full parameter details, check the official Ansible Ad-Hoc Commands Guide. [1] (/goto?url=CAEShwEBxCJF1yV_P77S3-MZHfoxYHjD-V9BYbwjukuCHmhVZ3QGdsByaPUxUCvGS9u8Qaq6ADXbZ3JGGkvkiTBYcxn9exxAxn6h0I4brihoZaM6ZOlBTkhEnD2qYNDFTaFxDIfV4P-Fi8yXbV6-Z4VRktBKezC4K-A6OewsCsNey7UakFmV_JXWcrc)
If you have a specific file operation in mind, tell me:
• The target path and desired state (file, directory, symlink, or delete)
• Required permissions or ownership
I can write the exact command for your setup.
