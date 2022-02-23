[.jsx]
expose react component to window
            <Modal
                ref={component =>
                    window.READMOO_MODAL = component}
            />

            <Button color="danger" onClick={toggle}>{123}</Button>