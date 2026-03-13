pkgname=diffty
_commit=d8fa6c14b4513a6eef548c8a6953dd85b8ac9e32
pkgver=0.0.2
pkgrel=1
pkgdesc='Local Git diff visualization and review tracking tool'
arch=('x86_64')
url='https://github.com/darccio/diffty'
license=('AGPL3')
depends=('git')
makedepends=('go')
source=("$pkgname-$pkgver.tar.gz::$url/archive/$_commit.tar.gz")
sha256sums=('a014abc33f3d1d0497830bcecfa227f78b08f7aba618f26e3c3cc41259975313')

build() {
    cd "$srcdir/$pkgname-$_commit"
    go build -o diffty ./cmd/diffty
}

check() {
    cd "$srcdir/$pkgname-$_commit"

    export HOME="$(mktemp -d)"
    export GIT_CONFIG_GLOBAL="$HOME/.gitconfig"

    git config --global user.name "makepkg"
    git config --global user.email "makepkg@example.invalid"
    git config --global init.defaultBranch main

    go test ./...
}

package() {
    cd "$srcdir/$pkgname-$_commit"
    install -Dm755 diffty "$pkgdir/usr/bin/diffty"
    install -Dm644 LICENSE "$pkgdir/usr/share/licenses/$pkgname/LICENSE"
}
