
LINUX BASIC COMMANDS PROJECT

Operating System Used: Arch Linux

==================================================

STEP 1: Create Directory
Command:
mkdir test_dir

Screenshot: 01_mkdir.png

--------------------------------------------------

STEP 2: Create File
Command:
touch example.txt

Screenshot: 02_touch.png

--------------------------------------------------

STEP 3: Rename File
Command:
mv example.txt renamed_example.txt

Screenshot: 03_mv.png

--------------------------------------------------

STEP 4: View File Content Using cat
Command:
cat /etc/passwd

Screenshot: 04_cat.png

--------------------------------------------------

STEP 5: View First 5 Lines
Command:
head -5 /etc/passwd

Screenshot: 05_head.png

--------------------------------------------------

STEP 6: View Last 5 Lines
Command:
tail -5 /etc/passwd

Screenshot: 06_tail.png

--------------------------------------------------

STEP 7: Search for "root"
Command:
grep root /etc/passwd

Screenshot: 07_grep.png

--------------------------------------------------

STEP 8: Compress Directory
Command:
zip -r test_dir.zip test_dir

Screenshot: 08_zip.png

--------------------------------------------------

STEP 9: Extract Zip File
Command:
unzip test_dir.zip -d unzipped_dir

Screenshot: 09_unzip.png

--------------------------------------------------

STEP 10: Download File from Internet
Command:
wget https://www.google.com/robots.txt

Screenshot: 10_wget.png

--------------------------------------------------

STEP 11: Change File Permissions
Command:
touch secure.txt
chmod 444 secure.txt
ls -l secure.txt

Screenshot: 11_chmod.png

--------------------------------------------------

STEP 12: Create Environment Variable
Command:
export MY_VAR="Hello, Linux"
echo $MY_VAR

Screenshot: 12_env.png
