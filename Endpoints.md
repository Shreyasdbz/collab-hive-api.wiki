
## **Endpoints**

### Profile : `/api/v1/profiles`

#### GET `/:userId`
**Description:** Get a user's full profile.
##### Request
- **Params:**
  - `userId` (string): ID of the user whose profile is being retrieved.
##### Response
- **Success:**
  - Status Code: 200
  - Body: `{ ProfileDetailsResponseDto }`
- **Not Found:**
  - Status Code: 404
  - Body: `{ message: string }`
- **Error:**
  - Status Code: 500
  - Body: `{ message: string }`

#### PUT `/`
**Description:** Update a user's profile details.
##### Request
- **Body:** `{ UpdateProfileDetailsRequestDto }`
##### Response
- **Success:**
  - Status Code: 200
  - Body: `{ ModifyProfileStandardResponseDto }`
- **Not Found:**
  - Status Code: 404
  - Body: `{ message: string }`
- **Error:**
  - Status Code: 500
  - Body: `{ message: string }`

#### POST `/links`
**Description:** Create a new profile link.  
##### Request
- **Body:** `{ CreateProfileLinkRequestDto }`
##### Response
- **Success:**
  - Status Code: 201
  - Body: `{ ModifyProfileStandardResponseDto }`
- **Bad Request:**
  - Status Code: 400
  - Body: `{ message: string }`
- **Error:**
  - Status Code: 500
  - Body: `{ message: string }`

#### DELETE `/links/:linkId`
**Description:** Delete a profile link.
##### Request
- **Params:**
  - `linkId` (string): ID of the link to be deleted.
##### Response
- **Success:**
  - Status Code: 200
  - Body: `{ ModifyProfileStandardResponseDto }`
- **Not Found:**
  - Status Code: 404
  - Body: `{ message: string }`
- **Error:**
  - Status Code: 500
  - Body: `{ message: string }`

### DTOs
**ModifyProfileStandardResponseDto**
```typescript
export interface ModifyProfileStandardResponseDto {
	message: string;
	profileId: string;
}
```

**GetProfileDetailsResponseDtoLink**
```typescript
export interface GetProfileDetailsResponseDtoLink {
	id: string;
	linkType: string;
	linkTitle: string;
	linkUrl: string;
}
```

**GetProfileDetailsResponseDtoProjectCard**
```typescript
export interface GetProfileDetailsResponseDtoProjectCard {
	id: string;
	name: string;
	creatorName: string;
	creatorAvatarUrl: string | null;
	updatedAt: string;
	isOpen: boolean;
}
```

**GetProfileDetailsResponseDto**
```typescript
export interface GetProfileDetailsResponseDto {
	id: string;
	name: string;
	email: string;
	avatarUrl: string | null;
	bio: string;
	activeProjectSlots: number;
	favorites: GetProfileDetailsResponseDtoProjectCard[];
	creatorProjects: GetProfileDetailsResponseDtoProjectCard[];
	collaborationProjects: GetProfileDetailsResponseDtoProjectCard[];
	links: GetProfileDetailsResponseDtoLink[];
}
```
  
**UpdateProfileDetailsRequestDto**
```typescript
export interface UpdateProfileDetailsRequestDto {
	name?: string;
	bio?: string;
	avatarUrl?: string | null;
}
```
  
**CreateProfileLinkRequestDto**
```typescript
export interface CreateProfileLinkRequestDto {
	linkType: string;
	linkTitle: string;
	linkUrl: string;
}
```

---

### Projects : `/api/v1/projects`
#### GET `/`

**Description:** Handles the `getProjectsSearchResults` functionality.
##### Query Parameters
- `sortBy: string`
- `roles: string[]`
- `technologies: string[]`
- `complexities: string[]`
- `page: number`
- `limit: number`
##### Response
- **Success**:
	- Status Code: 200
	- Body: `GetProjectSearchResultsResponseDto[]`
- **Error**:
	- Status Code: 500
	- Body: `{ message: string }`

#### GET `/:projectId`
**Description:** Handles the `getProjectDetails` functionality.
##### Request Params
- `projectId: string`
##### Response
- **Success**:
	- Status Code: 200
	- Body: `GetProjectDetailsResponseDto`
- **Not_found**:
	- Status Code: 404
	- Body: `{ message: string }`
- **Error**:
	- Status Code: 500
	- Body: `{ message: string }`

### DTOs
**ModifyProjectStandardResponseDto**
```typescript
{
	message: string;
	projectId: string;
}
```
  

**GetProjectSearchResultsResponseDto**
```typescript
{
	id: string;
	name: string;
	complexity: string;
	technologies: string[];
	roles: string[];
	creator: { id: string; name: string; avatarUrl: string | null };
	collaborators: { id: string; avatarUrl: string | null }[];
	favoriteCount: number;
	createdAt: string;
}
```

**GetProjectDetailsResponseDto**
```typescript
{
	id: string;
	name: string;
	description: string;
	isOpen: boolean;
	complexity: string;
	roles: string[];
	technologies: string[];
	creator: { id: string; name: string; avatarUrl: string | null };
	collaborators: { id: string; name: string; avatarUrl: string | null }[];
	createdAt: string;
	collaborationRequests: { id: string; sender: { id: string; name: string; avatarUrl: string | null }; message: string; isDeclined: boolean }[];
	favoriteCount: number;
	userHasFavorited: boolean;
	links: { id: string; linkType: string; linkTitle: string; linkUrl: string }[];
}
```

---
  
### Collaboration : `/api/v1/collaboration`

#### GET `/creator-requests`
**Description:** Get all collaboration requests for a user
##### Response
- **Success**:
	- Status Code: 200
	- Body: `GetCreatorProjectCollaborationRequestsResponseDto[]`
- **Unauthorized**:
	- Status Code: 401
	- Body: `{ message: string }`
- **Error**:
	- Status Code: 500
	- Body: `{ message: string }`

#### GET `/creator-projects`
**Description:** Get all project cards created by a user
##### Response
- **Success**:
	- Status Code: 200
	- Body: `GetCreatorProjectCardResponseDto[]`
- **Not_found**:
	- Status Code: 404
	- Body: `{ message: string }`
- **Unauthorized**:
	- Status Code: 401
	- Body: `{ message: string }`
- **Error**:
	- Status Code: 500
	- Body: `{ message: string }`

#### GET `/collaborator-projects`
**Description:** Get all projects a user is collaborating on
##### Response
- **Success**:
	- Status Code: 200
	- Body: `GetCollaboratorProjectCardResponseDto[]`
- **Not_found**:
	- Status Code: 404
	- Body: `{ message: string }`
- **Unauthorized**:
	- Status Code: 401
	- Body: `{ message: string }`
- **Error**:
	- Status Code: 500
	- Body: `{ message: string }`

#### POST `/:projectId`
**Description:** Create a new collaboration request
##### Response
- **Success**:
	- Status Code: 201
	- Body: `{ message: string }`
- **Bad_request**:
	- Status Code: 400
	- Body: `{ message: string }`
- **Unauthorized**:
	- Status Code: 401
	- Body: `{ message: string }`
- **Error**:
	- Status Code: 500
	- Body: `{ message: string }`

#### PUT `/:projectId`
**Description:** Manage collaborations
##### Response
- **Success**:
	- Status Code: 200
	- Body: `{ message: string }`
- **Bad_request**:
	- Status Code: 400
	- Body: `{ message: string }`
- **Unauthorized**:
	- Status Code: 401
	- Body: `{ message: string }`
- **Error**:
	- Status Code: 500
	- Body: `{ message: string }`

#### DELETE `/:projectId`
**Description:** Remove a collaboration
##### Response
- **Success**:
	- Status Code: 204
	- Body: `{ message: string }`
- **Bad_request**:
	- Status Code: 400
	- Body: `{ message: string }`
- **Unauthorized**:
	- Status Code: 401
	- Body: `{ message: string }`
- **Error**:
	- Status Code: 500
	- Body: `{ message: string }`

### DTOs

**GetCreatorProjectCollaborationRequestsResponseDto**
```typescript
{
	projectId: string;
	projectName: string;
	numberOfRequests: number;
}
```

**GetCreatorProjectCardResponseDto**
```typescript
{
	id: string;
	name: string;
	technologies: string[];
	collaborators: { id: string; name: string; avatarUrl: string }[];
	isOpen: boolean;
	numberOfActiveJoinRequests: number;
}
```

**GetCollaboratorProjectCardResponseDto**
```typescript
{
	id: string;
	name: string;
	technologies: string[];
	creatorName: string;
	creatorAvatarUrl: string;
	collaborators: { id: string; name: string; avatarUrl: string }[];
}
```

**ManageCollaborationRequestDto**
```typescript
{
	requestsAccepted: string[];
	requestsDeclined: string[];
	collaboratorsRemoved: string[];
}
```