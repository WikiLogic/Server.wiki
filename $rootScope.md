We are using `$rootScope` to hold state info:

```
$rootScope {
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