
## Simplified Version Control System

---

# 1. Overview

This project implements a simplified version control system similar to Git.  
The system demonstrates core operating system concepts such as file handling, hashing, indexing, tree structures, and commit management.

The implemented system supports:

- Repository initialization
- File staging (index)
- Object storage using hashing
- Tree creation
- Commit creation
- Commit history display

This project helps understand how real-world version control systems manage data efficiently and maintain integrity.

---

# 2. Objective

The objective of this assignment is to design and implement a basic version control system that demonstrates:

- File system operations
- Content-addressable storage
- Hashing for data integrity
- Indexing and metadata management
- Version tracking using commits

This assignment provides practical understanding of version control mechanisms used in modern software development.

---

# 3. System Workflow

File → Index → Tree → Commit → Log

Step-by-step flow:

1. User creates a file
2. File is staged in the index
3. A tree object represents the directory structure
4. A commit object records the snapshot
5. The log displays commit history

---

# 4. Modules Implemented

## 4.1 object.c — Object Storage

Responsible for storing data as hashed objects.

Functions implemented:

- object_write()
- object_read()

Key features:

- Uses SHA-256 hashing
- Ensures data integrity
- Prevents duplicate storage
- Stores objects in `.pes/objects`

---

## 4.2 tree.c — Tree Management

Responsible for generating tree objects from staged files.

Function implemented:

- tree_from_index()

Purpose:

- Represents directory structure
- Connects index to commit
- Stores tree object

---

## 4.3 index.c — Staging Area

Responsible for managing staged files.

Functions implemented:

- index_load()
- index_save()
- index_add()
- index_find()

Purpose:

- Tracks staged files
- Stores metadata
- Maintains file state

---

## 4.4 commit.c — Commit Management

Responsible for creating commit objects.

Functions implemented:

- commit_create()
- commit_walk()

Purpose:

- Records project snapshots
- Maintains version history

---

## 4.5 pes.c — Command Interface

Responsible for handling user commands.

Supported commands:

- init
- add
- commit
- log
- status

---

# 5. Technologies Used

- C Programming Language
- Linux / Ubuntu
- File System Operations
- SHA-256 Hashing
- Makefile Build System

---

# 6. Compilation

Run:

make

---

# 7. Execution Steps and Outputs

---

## Step 1 — Compile the Program

Command:

make

Output:

Program compiled successfully.

---

## Step 2 — Initialize Repository

Command:

./pes init

Output:

Initialized empty PES repository in .pes/

---

## Step 3 — Create a File

Command:

echo "hello world" > hello.txt

---

## Step 4 — Add File to Index

Command:

./pes add hello.txt

Output:

Staged changes:
staged: hello.txt

---

## Step 5 — Commit Changes

Command:

./pes commit -m "Initial commit"

Output:

Commit created successfully  
Committed: <commit_id> Initial commit

---

## Step 6 — View Commit History

Command:

./pes log

Output:

Commit history walk invoked

---

# 8. Screenshots Description

All screenshots are stored in the **screenshots** folder.

---

## Phase 1 — Object Storage

Command executed:

make test_objects  
./test_objects

This screenshot demonstrates:

- Blob storage functionality
- Duplicate handling
- Data integrity verification
- Successful object storage tests

---

## Phase 2 — Tree Creation

Command executed:

make test_tree  
./test_tree

This screenshot demonstrates:

- Tree serialization
- Directory structure representation
- Deterministic tree output

---

## Phase 3 — Index Operations

Commands executed:

./pes init  
./pes add hello.txt  
./pes status  

This screenshot demonstrates:

- Repository initialization
- File staging
- Index management

---

## Phase 4 — Commit Creation

Commands executed:

./pes commit -m "Initial commit"  
./pes log  

This screenshot demonstrates:

- Commit creation
- Commit message storage
- Commit history functionality

---

# 9. Project Structure

os-u4-orange-problem/

object.c  
tree.c  
index.c  
commit.c  
pes.c  

object.h  
tree.h  
index.h  
commit.h  
pes.h  

Makefile  

README.md  

screenshots/

phase1_object_test.png  
phase2_tree_test.png  
phase3_index_operations.png  
phase4_commit_output.png  

---

# 10. How to Run the Project

make

./pes init

echo "test file" > file.txt

./pes add file.txt

./pes commit -m "Test commit"

./pes log

---

# 11. Files Modified in This Assignment

The following implementation files were modified:

object.c  
tree.c  
index.c  
commit.c  

Other files remained unchanged:

pes.c  
header files (.h)  
Makefile  

---

# 12. Conclusion

This project successfully implements a simplified version control system demonstrating essential operating system concepts such as:

- File handling
- Hashing
- Indexing
- Tree creation
- Version tracking

The system provides a clear understanding of how version control tools manage data efficiently and maintain integrity.

---
