Welcome to the microblog wiki!

@app.route('/user/<name>')
def user(name):
    return '<h1>Hello, {}!</h1>'.format(name)
<name> any thing in angular bracket will be dynamic part and can be passed as argument