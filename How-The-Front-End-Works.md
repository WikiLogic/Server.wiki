We are using `$rootScope` to hold information about the current state.  This is what it looks like:

```
$rootScope {
    state : {
        search : 'string',
        
    },
    user : {
        <the current user object>
    },
    focus : {
        description: 'string',
        axiom: false,
        status: false,
        flags: 'string', //of single letters with pre assigned meanings
        supporting: [{
            status: true,
            reasons: [{ Claim / draftClaim Ref }]
        }],
        opposing: [{
            status: true,
            reasons: [{ Claim / draftClaim Ref }]
        }],
        usedIn: [{
            status: true,
            reasons: [{ Claim / draftClaim Ref }]
        }],
        meta: {
            author: { User Ref },
            created: Date.now,
            published: false,
            statusChangeCount: Int,
            viewCount: Int
        }
    }
}
```

`$rootScope.user` holds the user object...
`$rootScope.focus` holds whatever claim / draftClaim the user is looking at in detail or editing.

---

Controllers and services... (single flow?).

The bulk of the work happens in the services. The controllers mainly bind buttons to the correct function within the relevant service.