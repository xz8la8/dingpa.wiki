# dingpa（主应用）

## registerMicroApps

- (microApps: Array<{name: string, activePath: string | (url: string) => boolean, scripts: string[], styles: string[]}>) => void

注册微应用入口（js、css）

## bootstrap

- (options: { showLoading: () => void, hideLoading: () => void }, routeOrNot?: boolean = true) => void

启动并触发微应用挂载

## setContainer

- (container: string | HTMLElement) => void

设置微应用挂载节点

## routeMicroApp

- (pathname: string) => boolean

根据 pathname（url）路由到相应微应用，返回值代表是否匹配微应用。

## matchRoutes

- (routes: RouteConfig[]) => (pathname: string) => boolean

是否匹配主应用路由

# @dingpa/app（微应用）

## mount

- (container: HTMLElement, props: Record<string, any>) => void

挂载微应用

## unmount

- (container: HTMLElement) => void

卸载微应用

## isInDingpa

- () => boolean

应用是否处于微前端环境