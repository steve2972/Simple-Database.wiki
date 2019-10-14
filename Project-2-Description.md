# Project 2 Milestone 2

## Basic Schema

### Layered Architecture

**main.c** -> User-level 코드로, 사용자가 사용하는 interface를 제공합니다.

  **^**

**dbm.c** -> 비교적 high-level 코드로, 데이터베이스에 insert, delete, find와 같은 함수를 call합니다.

  **^**

**bpt.c** -> B-tree관리하고 적합한 페이지에 데이터를 작성하는 역할을 합니다.

  **^**

**fm.c** -> 모든 파일 management를 관리함. Responsibilities include: creating new pages, allocating free pages, setting and getting values from the pages, etc.


--------------------------------------------------------------------------------------

## Call Path of I/O Operations

### Global Variables

- uint64_t
   - **pagenum_t**: Determines the (offset/pagesize) of the pages
   - **offset_t**: Determines how far along the records/entries a certain value is
- **extern int file**: Set to the file opened by `db_open`
- **extern page_t header**: Global value that points to the page containing the Header page

<br>

### INSERT operation

<br>

```
///db.c에서 
db_insert(keyNum key, char * value) {
    Record record * makeRecord(key, value); // 데이터베이스에 삽입 가능한 형태의 Record를 만들기 위한 helper함수
    Insert(getRootPageOffset(&header), record); // bpt.c으로 Insert 관리하는 함수 호출
}

// Go to bpt.c

//1. Case: 아직 Tree가 존재하지 않다면 새로운 Tree를 생성하여 Insert를 진행합니다
startNewTree(record);

//2. Case: Tree가 존재하면, 해당하는 Leaf Page를 찾고, 새로운 Record가 들어갈 자리가 있는지 확인합니다.
offset_t leaf_offset = findLeaf(root, record->key);

// 2.1 Case:  Leaf에 자리가 있다면, 바로 Insert진행합니다.
    insertIntoLeaf(leaf_offset, record);  // fm.c로 내려가고 file_write_page()해서 fsync()를 통하여 페이지를 저장합니다.

// 2.2 Case: Leaf에 자리가 없다면, Leaf Page를 Split 하고, 새로운 Internal Page가 필요하다면 만들고, Split된 두 페이지를 Parent에 link합니다.
    insertIntoLeafAfterSplitting(root, leaf_offset, record);
```



### DELETE operation

```
///db.c에서 
db_delete(keyNum key) {
    delete(key)   // bpt.c 에서 delete를 관리하는 함수를 호출합니다.
}

// Go to bpt.c

offset_t root = deleteRecord(getRootPageOffset(&header), key); // delete진행 이후 새로운 root offset이 어디있는지 알기 위한 함수입니다.

deleteRecord(offset_t root, keyNum key){
   // 이 함수는 key가 지명하는 record가 존재하는지, 그리고 만약 leaf page에 key가 존재한다면, 해당하는 value가 존재하는지 확인하합니다.
   // 만약 존재한다면, 해당하는 record 삭제를 진행합니다.
   
   root = deleteEntry(root, deletionKey, deletionRecord) // deletionKey: 해당 leafPage,  deletionRecord: 해당하는 record
}

deleteEntry(offset_t root, offset_t 삭제할 페이지 n, Record * record)
- numKeys = removeEntryFromNode(n, record) // 일단 페이지에서 기록을 삭제한 다음, 남은 key의 갯수를 구하고 numKeys에 저장합니다.
// n이 root인 경우
    return adjustRoot(root); // 삭제할 기록의 Leaf Page가 Root인 경우, root을 재조성 한 다음 root을 다시 return 합니다. 만약 Key 가 없으면, 새로우 root입니다.
// numKeys < 1 인 경우: delayed merge이므로 한 페이지에 레코드가 한 개가 남을 때 까지 coalesce를 진행하지 않습니다.
    return coalesceNodes(root, n)

// root가 존재하는 경우, 새로운 root을 header 페이지에 기록합니다.
setRootPageOffset(&header, root);
file_write_page(0, &header);



```

---
## Structural Modifications (Split & Merge)

<br>


### SPLIT

Split은 Leaf Page에서 Record가 32개 꽉 차있고, 더 이상 들어갈 수 없을때 일어날 수 있고, Internal Page에 248개의 Entry가 다 차서, 더 이상 들어갈 수 없을 때 일어납니다. 즉, Split은 두 곳에서 일어납니다.

1. **Leaf Page**
   - 조건: Leaf Page의 numKeys = 32개 이므로 더 이상 새로운 Record가 들어갈 수 없을 때 발동합니다.
   - 방법:
      - 기존 Leaf Page에 있는 Key들을 절반으로 나눈 후, 새로운 Leaf Page를 생성하여 절반 씩 저장합니다.
      - 오른쪽 Page ( 새로운 Leaf Page)의 첫 번째 key값을 Parent Page (Internal Page)의 Entry에 저장합니다.

2. **Internal Page**
  - 조건: Internal Page의 numKeys = 248이상으로 새로운 Entry가 Leaf Page에 추가 되어 Push Up이 된다면, Internal Node Split을 진행합니다.
  - 방법:
     - Root Page가 아닐 때, Leaf Page의 Split과 매우 흡사합니다. Entry 개수를 절반으로 자른 후, 반은 Left Internal Node, 절반은 Right Internal Node Page에 저장합니다.
     - 오른쪽 Internal Node Page의 첫 번 째 키가 상위 Parent들 간에 적당한 위치에 들어가도록 Push Up을 진행하고, Root을 update합니다.


### MERGE

Merge는 Leaf Page에서 더이상 Record가 남아있지 않았을 때 (Delayed Merge)다른 Page들과 coalesce해야할 때 발동합니다. Merge는 Leaf Page에서 나타날 뿐만 아니라, Internal Page에서도 더이상 Entry가 없을 때, Neighbor Internal Page와 Merge를 하게 됩니다.

1. **Leaf Page**에서 Merge를 하는 경우:
  - Delete operation을 진행 한 다음, 삭제할 Page와 Neighbor Page를 Switch한 다음, 삭제할 Page의 위치에 있는 페이지를 삭제합니다.
  - 페이지를 삭제할 때, file_free_page()로 free page list에 추가합니다.
2. **Internal Page**에서 Merge를 하는 경우:
  - Delete operation으로 Internal Page의 Entry를 삭제한 다음, Neighbor Internal Page와 Switch 합니다.
  - Switch한 위치의 페이지는 Free Page List에 추가하고, 각 Internal Page의 oneMorePageOffset가 적합한 위치를 가르키도록 맞춥니다.

<br>


---

## Additional Designs for Creating and Managing an On-Disk B+ Tree


<br>

**File management API's**

- `openDB(char * pathname)`: If a file with the name <pathname> exists, open it with R/W authorities. If not, create a new file with the name <pathname>
- `file_alloc_page()`: Generalized function to allocate new free pages whenever needed. Allocates on-disk free pages from the free page list.
- `file_free_page(pagenum_t pagenum)`: Frees an on-disk page into the free page list. Also sets the header page's free page offset to this free page.
- `file_read_page(pagenum_t pagenum, page_t * dest)`: Reads the content of the page located at pagenum. Copies the content to dest.
- `file_write_page(pagenum_t pagenum, page_t * dest)`: Writes the content of dest to the page located at pagenum. Also synchronizes the file.


**Library API's**

- `int open_table(char * pathname)`: Calls the function openDB(pathname) from the File Management API's
  - Creates a unique table id using the character pointers in pathname with the function `return atoi(pathname)`
  - If a data file already exists with the name pathname, open the file and read the header.
- `int db_insert(keyNum key, char * value)`: 
- `int db_find(keyNum key, char * ret_val)`
   - If successfully found the value, copy the contents to ret_val
   - TODO: add the implementation of copying the contents of record to ret_val
   - Right now, the db_find only prints the value found under key to the console.
- `int_db_delete(keyNum key)`

**Faster Implementation**

- Heavy I/O with file management:
  - Implemented "delayed merge"