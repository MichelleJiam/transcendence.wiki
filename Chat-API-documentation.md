The chat API consists of 4 different components, the chat itself, its messages, penalties and the blocklist.

- [Chat/message API](https://github.com/MichelleJiam/transcendence/wiki/Chat-API-documentation#chatmessage-api)
- [Blocklist API](https://github.com/MichelleJiam/transcendence/wiki/Chat-API-documentation#blocklist-api)

# Chat/Message API

- [GET requests](https://github.com/MichelleJiam/transcendence/wiki/Chat-API-documentation#get-requests)
- [POST requests](https://github.com/MichelleJiam/transcendence/wiki/Chat-API-documentation#post-requests)
- [PUT requests](https://github.com/MichelleJiam/transcendence/wiki/Chat-API-documentation#put-requests)
- [DELETE requests](https://github.com/MichelleJiam/transcendence/wiki/Chat-API-documentation#delete-requests)

## Get requests

### Grab single chat by id

`/chat/:id` 

```tsx
getChatroomInfoById(@Param("id", ParseIntPipe) id: number): Chatroom;

returns an object:
class Chatroom {
	id!: number;
  type!: string; // public, private, password
	password!: string; // needs hashing
	chatroomName!: string;
	message!: Message[];
	penalty!: Penalty[];
	owner!: User;
  member!: User[];
  admin!: User[];
}
```

Grabs the chatroom info belonging to a certain ID.

### Grabs chatrooms that a user is a part of

`/chat/user/:userId`

```tsx
@Param("userId", ParseIntPipe) userId: number,
  ): Promise<Chatroom[]>;

returns a list of Chatrooms:
class Chatroom {
	id!: number;
  type!: string; // public, private, password
	password!: string; // needs hashing
	chatroomName!: string;
	message!: Message[];
	penalty!: Penalty[];
	owner!: User;
  member!: User[];
  admin!: User[];
}
```

Grabs all chatrooms a user is a member of.

### Grabs chatrooms by type

`/chat/type/:type`

```tsx
@Get("type/:type")
  async getChatroomByType(@Param("type") type: string): 
Promise<Chatroom[]>;

returns a list of Chatrooms:
class Chatroom {
	id!: number;
  type!: string; // public, private, password
	password!: string; // needs hashing
	chatroomName!: string;
	message!: Message[];
	penalty!: Penalty[];
	owner!: User;
  member!: User[];
  admin!: User[];
}
```

Grabs all chatrooms of a certain type

### grabs messages from chatroom

`/chat/:chatroomId/messages`

```tsx
async getMessagesFromChatroom(
    @Param("chatroomId", ParseIntPipe) chatroomId: number,
  ): Promise<Message[]>

returns a list of messages:
class Message {
  public id!: number;
  public body!: string;
  createdAt!: Date;
  public userId!: User;
  public chatroomId!: Chatroom;
}
```

Grabs messages of a certain chatroom

### grabs messages of chat that are visible for a certain user

`/chat/:chatroomId/user/:userId/messages`

```tsx
async getMessagesFromChatroomForUser(
    @Param("chatroomId", ParseIntPipe) chatroomId: number,
    @Param("userId", ParseIntPipe) userId: number,
  ): Promise<Message[]>;

returns a list of messages:
class Message {
  public id!: number;
  public body!: string;
  createdAt!: Date;
  public userId!: User;
  public chatroomId!: Chatroom;
}
```

Grabs all visible messages for a specific user. Blocked messages have been filtered out.

### grabs penalties for chat

`/chat/:chatroomId/penalties`

```tsx
async getPenaltiesFromChatroom(
    @Param("chatroomId", ParseIntPipe) chatroomId: number,
  ): Promise<Penalty[]>

returns a list of penalties:
class Penalty {
	id: number;
	time: Date;
	penaltyType: string;
	user: User;
	chatroom: Chatroom;
}
```

### Is Admin of Chat

`chat/:chatroomId/is_admin/:adminId`

```tsx
async isAdmin(
    @Param("chatroomId", ParseIntPipe) chatroomId: number,
    @Param("adminId", ParseIntPipe) adminId: number,
  ): Promise<boolean>

returns true if userId is an admin of the chat, 
or false if they are not
```

### Is Member of Chat

`chat/:chatroomId/is_member/:memberId`

```tsx
async isMember(
    @Param("chatroomId", ParseIntPipe) chatroomId: number,
    @Param("memberId", ParseIntPipe) memberId: number,
  ): Promise<boolean>

returns true if userId is a member of the chat, 
or false if they are not
```

### Is Owner of Chat

`chat/:chatroomId/is_owner/:ownerId`

```tsx
async isOwner(
    @Param("chatroomId", ParseIntPipe) chatroomId: number,
    @Param("ownerId", ParseIntPipe) ownerId: number,
  ): Promise<boolean>

returns true if userId is the owner of the chat, 
or false if they are not
```

## POST requests

### Create Chatroom

`/chat/create`

```tsx
@Post("create")
  async createChatroom(
    @Body() createChatroomDto: CreateChatroomDto,
  ): Promise<Chatroom | undefined>

CreateChatroomDto:
class CreateChatroomDto {
  type!: string;
  chatroomName!: string;
  password!: string;
  user!: number;
  otherUser?: number;
}

returns: 
class Chatroom {
	id!: number;
  type!: string; // public, private, password
	password!: string; // needs hashing
	chatroomName!: string;
	message!: Message[];
	penalty!: Penalty[];
	owner!: User;
  member!: User[];
  admin!: User[];
}
```

Creates a chatroom using the **createChatroomDto** object. If an error occurs, a 4xx is thrown.

### Create Message

`/chat/post_message` - ****************DEV ONLY****************

```tsx
async postMessageToChatroom(
    @Body() createMessageDto: CreateMessageDto,
  ): Promise<Message>

createMessageDto:
class CreateMessageDto {
  chatroomId!: number;
  body!: string;
  userId!: number;
}

returns:
class Message {
  public id!: number;
  public body!: string;
  createdAt!: Date;
  public userId!: User;
  public chatroomId!: Chatroom;
}

```

workaround for populating database manually, will be removed on production

### Create Penalty

`/chat/:chatroomId/admin/:adminId/penalty`

```tsx
async createPenalty(
    @Param("chatroomId", ParseIntPipe) chatroomId: number,
    @Param("adminId", ParseIntPipe) adminId: number,
    @Body() createPenaltyDto: CreatePenaltyDto,
  ): Promise<Penalty>

createPenaltyDto:
class CreatePenaltyDto {
  penaltyType!: string;
  user!: number;
  chatroom!: number;
}

returns:
class Penalty {
	id: number;
	time: Date;
	penaltyType: string;
	user: User;
	chatroom: Chatroom;
}
```

Creates a penalty of type **ban** or ********mute********

## PUT requests

### Add member to chatroom

`/chat/:chatroomId/add/member`

```tsx
async addMemberToChatroomById(
    @Param("chatroomId", ParseIntPipe) chatroomId: number,
    @Body() addMemberDto: AddMemberDto,
  ): Promise<Chatroom | undefined>

addMemberDto:
class AddMemberDto {
  member!: number;
  password?: string;
}

returns:
class Chatroom {
	id!: number;
  type!: string; // public, private, password
	password!: string; // needs hashing
	chatroomName!: string;
	message!: Message[];
	penalty!: Penalty[];
	owner!: User;
  member!: User[];
  admin!: User[];
}
```

adds a member to the chat and returns the updated chatroom

### add Admin to chatroom

`/chat/:chatroomId/add/admin`

```tsx
async addAdminToChatroomById(
    @Param("chatroomId", ParseIntPipe) chatroomId: number,
    @Body() addAdminDto: AddAdminDto,
  ): Promise<Chatroom | undefined>

addAdminDto:
class AddAdminDto {
  newAdmin!: number;
  byAdmin!: number;
}

returns:
class Chatroom {
	id!: number;
  type!: string; // public, private, password
	password!: string; // needs hashing
	chatroomName!: string;
	message!: Message[];
	penalty!: Penalty[];
	owner!: User;
  member!: User[];
  admin!: User[];
}
```

adds an Admin to the chat and returns the updated chatroom

### swap owner of chatroom

`/chat/:chatroomId/change_owner`

```tsx
async changeOwnerofChatroomById(
    @Param("chatroomId", ParseIntPipe) chatroomId: number,
    @Body() swapOwnerDto: SwapOwnerDto,
  ): Promise<Chatroom | undefined>

swapOwnerDto:
class SwapOwnerDto {
  oldOwner!: number;
  newOwner!: number;
}

returns:
class Chatroom {
	id!: number;
  type!: string; // public, private, password
	password!: string; // needs hashing
	chatroomName!: string;
	message!: Message[];
	penalty!: Penalty[];
	owner!: User;
  member!: User[];
  admin!: User[];
}
```

changes owner

### update chatroom info

`/chat/:chatroomId/admin/:adminId/update/info`

```tsx
async updateChatroomInfoById(
    @Param("chatroomId", ParseIntPipe) chatroomId: number,
    @Param("adminId", ParseIntPipe) adminId: number,
    @Body() updateChatroomDto: UpdateChatroomDto,
  ): Promise<Chatroom | undefined>

updateChatroomDto:
export class UpdateChatroomDto {
  type?: string;
  chatroomName?: string;
  password?: string;
}

returns:
class Chatroom {
	id!: number;
  type!: string; // public, private, password
	password!: string; // needs hashing
	chatroomName!: string;
	message!: Message[];
	penalty!: Penalty[];
	owner!: User;
  member!: User[];
  admin!: User[];
}
```

updates info of chat

## DELETE requests

### delete user from chatroom

`/chat/delete/:userId`

```tsx
async deleteUserFromChatroom(
    @Param("chatroomId", ParseIntPipe) chatroomId: number,
    @Param("userId", ParseIntPipe) userId: number,
  ): Promise<Chatroom | undefined>
```

deletes user from chatroom

### kick user from chatroom

`/chat/:chatroomId/admin/:adminId/delete/user/:userId`

```tsx
  async deleteUserFromChatroom(
    @Param("chatroomId", ParseIntPipe) chatroomId: number,
    @Param("adminId", ParseIntPipe) adminId: number,
    @Param("userId", ParseIntPipe) userId: number,
    @currentUser() user: User,
  ): Promise<Chatroom | undefined>
```

### delete admin from chatroom

`/chat/:chatroomId/admin/:adminId/delete/:toDeleteId`

```tsx
async deleteAdminFromChatroom(
    @Param("chatroomId", ParseIntPipe) chatroomId: number,
    @Param("adminId", ParseIntPipe) adminId: number,
    @Param("toDeleteId", ParseIntPipe) toDeleteId: number,
  ) : Promise<Chatroom | undefined>
```

deletes admin from chatroom

### leave chatroom

`/chat/:chatroomId/user/:userId/leave`

```tsx
async leaveChatroom(
    @Param("chatroomId", ParseIntPipe) chatroomId: number,
    @Param("userId", ParseIntPipe) userId: number,
  ): Promise<Chatroom | string | undefined>
```

user leaves the chatroom, if last user leaves the chatroom is deleted.

# Blocklist API

- [GET requests](https://github.com/MichelleJiam/transcendence/wiki/Chat-API-documentation#get-requests-1)
- [POST requests](https://github.com/MichelleJiam/transcendence/wiki/Chat-API-documentation#post-requests-1)
- [DELETE requests](https://github.com/MichelleJiam/transcendence/wiki/Chat-API-documentation#delete-requests-1)

## GET requests

### Get blocklist of current user
`/blocklist/user/:userId`

```tsx
async getBlockedUsersForUser(
    @Param("userId", ParseIntPipe) userId: number,
  ): Promise<Blocklist[]>

returns list of Blocklist:
class Blocklist {
  id!: number;
  blocklistOwner!: User;
  blockedUser!: User;
}
```

grabs users blocked by a certain user

## POST requests

### Create a new block entry
`/blocklist/create`

```tsx
async blockUser(
    createBlockDto: CreateBlockDto,
  ): Promise<Blocklist | undefined>

createBlocklistDto:
class CreateBlockDto {
  blocklistOwner!: number;
  blockedUser!: number;
}

returns Blocklist entry:
class Blocklist {
  id!: number;
  blocklistOwner!: User;
  blockedUser!: User;
}
```

## DELETE requests

### Remove a block entry
`/blocklist/delete`

```tsx
async removeBlock(deleteBlockDto: DeleteBlockDto): 
Promise<void>

deleteBlockDto:
class DeleteBlockDto {
  blocklistOwner!: number;
  blockedUser!: number;
}

```
