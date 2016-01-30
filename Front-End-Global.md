We are using `$rootScope` to hold information about the current state.  This is what it looks like:

```
$rootScope {
    search: {
        term: 'search term',
        results: [],
        draftResults: [],
        order: 'the order',
        selectedResult: {}
    },
    state : {
        search : 'string',
    },
    user : {
        meta : {
            unPublished : [],
            published : [],
            trashed : []
        }
    },
    theFocusLocation: {
        type : "side|group|reason|word",
        side: "supporting|opposing",
        group: "Index",
        reason: "Index",
        wordIndex: "Index",
        word: "string"
    },
    focus : {
        object: {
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
        },
        highlight: {}
    },
    alerts {
        settings: {
            enabled: true,
            level: 'high',
            duration: 5
        },
       list: []
    }
}
```

`$rootScope.user` holds the user object...
`$rootScope.focus` holds whatever claim / draftClaim the user is looking at in detail or editing.

---

Controllers and services... (single flow?).

The bulk of the work happens in the services. The controllers mainly bind buttons to the correct function within the relevant service.