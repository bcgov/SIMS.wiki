This is page is intended to define decisions about code, patterns and whatever else that represents what the Teams must try it best to follow.

## Coding typescript

**How to declare a enum**
```typescript
/**
 * Enumeration types for Notes.
 */
export enum NoteType {
  /**
   * Note type general.
   */
  General = "General",
  /**
   * Note type Restriction.
   */
  Restriction = "Restriction",
  /**
   * Note type System.
   */
  System = "System Actions",
  /**
   * Note type Program.
   */
  Program = "Program",
}
```