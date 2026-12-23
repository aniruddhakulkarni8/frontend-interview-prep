# Day 12 — Security best practices

**Category:** System design

**Goal:** XSS, CSRF, JWT handling, route guards, interceptors for token refresh, OWASP frontend checklist.

## Question

How do you store JWTs in a browser app, and how does an interceptor refresh them safely?

## Answer

Prefer **httpOnly, Secure, SameSite cookies** set by the backend so JavaScript cannot read the token (mitigates XSS token theft). If you must use the Authorization header, keep access tokens short-lived in memory and refresh via a dedicated endpoint; avoid `localStorage` for long-lived secrets.

Use route guards for coarse auth/role checks (UX, not the only security layer — APIs must authorize). An interceptor attaches the access token, and on `401` queues retries while a single refresh runs to avoid stampedes. CSRF matters for cookie-based sessions — use SameSite and anti-CSRF tokens for state-changing requests. Angular’s default sanitization helps against XSS; never bypass it with untrusted `innerHTML`.

## Code

```ts
@Injectable()
export class AuthInterceptor implements HttpInterceptor {
  private refresh$?: Observable<string>;

  constructor(private auth: AuthService) {}

  intercept(req: HttpRequest<unknown>, next: HttpHandler): Observable<HttpEvent<unknown>> {
    const token = this.auth.accessToken;
    const authReq = token
      ? req.clone({ setHeaders: { Authorization: `Bearer ${token}` } })
      : req;

    return next.handle(authReq).pipe(
      catchError((err: HttpErrorResponse) => {
        if (err.status !== 401) return throwError(() => err);
        this.refresh$ ??= this.auth.refresh().pipe(
          tap((t) => this.auth.setAccessToken(t)),
          finalize(() => (this.refresh$ = undefined)),
          shareReplay(1),
        );
        return this.refresh$.pipe(
          switchMap((t) =>
            next.handle(req.clone({ setHeaders: { Authorization: `Bearer ${t}` } })),
          ),
        );
      }),
    );
  }
}
```

## More questions
