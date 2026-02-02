## 개요

Nest.js 서버를 개발하며, 컨트롤러에서 인증된 사용자 정보를 직접 추출하는 코드가
여러 곳에 반복되는 문제를 겪었습니다.

 `createParamDecorator()`를 활용해 인증 사용자 정보 추출 로직을 커스텀 데코레이터로 분리하고,
컨트롤러의 책임을 명확히 한 과정을 소개합니다.

## Nest.js 커스텀 데코레이터?

 Nest.js의 커스텀 데코레이터를 사용해 특정 메서드, 클래스에 메타 데이터를 넣거나 값을 추출할 수 있습니다. 기본적으로 제공되는 `@Req()`, `@Body()`, `@Param()` 외에도 개발자가 직접 `createParamDecorator()` 함수를 사용해 특정 데이터를 추출하는 커스텀 데코레이터를 만들 수 있습니다. 이를 통해 특정 메서드의 반복되는 로직을 관리할 수 있습니다.  

 

프로젝트에서 커스텀 데코레이터를 사용한 예시를 알아보겠습니다.

```tsx
@Injectable()
export class JwtAuthGuard implements CanActivate {

  constructor(
    private readonly jwtTokenDecoder: JwtTokenDecoder,
    private readonly reflector: Reflector,
  ) {}

  canActivate(context: ExecutionContext): boolean {
    const request = context.switchToHttp().getRequest<Request>();
    const token = this.extractTokenFromHeader(request);
    const payload = this.jwtTokenDecoder.decodeToken(token);
    request['user'] = { userId: payload.sub, role: payload.role };

    return true;
  }
```

 우선, `JwtAuthGuard`는 jwt 토큰을 HTTP 요청의 `Authorization` 헤더에서 토큰을 추출한 뒤 토큰의 서명을 확인하고 request 객체에 `user` 값을 주입합니다.

 `request`객체의 인증된 사용자 정보를 얻기 위한 `@GetUser()` 커스텀 데코레이터의 예시입니다. 

```tsx
import { createParamDecorator, ExecutionContext } from '@nestjs/common';
import { Request } from 'express';

export const GetUser = createParamDecorator(
  (_data: unknown, context: ExecutionContext) => {
    const request = context.switchToHttp().getRequest<Request>();
    const user = request['user'] as { userId: string } | undefined;
    return user ? user.userId : null;
  },
);
```

`ExecutionContext`로부터 `request`객체를 받아 `user.userId` 를 반환하도록 구현했습니다. 

## AS-IS

기존의 코드는 `모든 컨트롤러 클래스`의 `모든 메서드`가 인증된 사용자 정보를 얻기 위해 아래의 코드를 반복적으로 사용하고 있었습니다.

```tsx
@Get('me')
  async getMe(@Req() req: Request): Promise<UserInfoResponse> {
    // 반복되는 로직
    const userId = req.user!.userId; 
		
		// ... 비즈니스 로직
  }
```

 이러한 코드 반복의 문제점은 반복되는 코드 작성으로 생산성이 저하되고 코드의 전체 용량이 증가하는 문제가 있습니다

 또한, 비즈니스 로직에 집중해야 할 컨트롤러가 인증 사용자 정보를 직접 추출하는 책임까지 가지게 되어 `request` 객체의 인증 정보 스펙 변경(`req.user`) 시 수정 범위가 넓어져 리팩터링을 어렵게 만듭니다.

## TO-BE

`@GetUser()` 데코레이터를 사용하여 다음과 같이 개선했습니다.

```tsx
@Get('me')
  async getMe(@GetUser() userId: string): Promise<UserInfoResponse> {
    return await this.userService.getUserProfile(userId);
  }
```

이를 통해 컨트롤러의 메서드는 오직 비즈니스 로직에만 집중할 수 있는 형태가 되어 전반적인 코드 가독성을 개선할 수 있었습니다. 또한, 인증된 사용자 정보 추출 로직을 데코레이터 한 곳으로 모아, 이후 스펙 변경에도 컨트롤러를 수정하지 않도록 만들었습니다.