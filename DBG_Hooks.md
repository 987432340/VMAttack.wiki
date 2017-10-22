IDADebugger 继承了DBG_Hooks，并且继承了很多方法

``` python
class DBG_Hooks(object):
    """
    Proxy of C++ DBG_Hooks class
    """
    thisown = _swig_property(lambda x: x.this.own(), lambda x, v: x.this.own(v), doc='The membership flag')
    __repr__ = _swig_repr
    __swig_destroy__ = _idaapi.delete_DBG_Hooks
    __del__ = lambda self : None;
    def hook(self, *args):
        """
        hook(self) -> bool
        """
        return _idaapi.DBG_Hooks_hook(self, *args)

    def unhook(self, *args):
        """
        unhook(self) -> bool
        """
        return _idaapi.DBG_Hooks_unhook(self, *args)

    def dbg_process_start(self, *args):
        """
        dbg_process_start(self, pid, tid, ea, name, base, size)
        """
        return _idaapi.DBG_Hooks_dbg_process_start(self, *args)

    def dbg_process_exit(self, *args):
        """
        dbg_process_exit(self, pid, tid, ea, exit_code)
        """
        return _idaapi.DBG_Hooks_dbg_process_exit(self, *args)

    def dbg_process_attach(self, *args):
        """
        dbg_process_attach(self, pid, tid, ea, name, base, size)
        """
        return _idaapi.DBG_Hooks_dbg_process_attach(self, *args)

    def dbg_process_detach(self, *args):
        """
        dbg_process_detach(self, pid, tid, ea)
        """
        return _idaapi.DBG_Hooks_dbg_process_detach(self, *args)

    def dbg_thread_start(self, *args):
        """
        dbg_thread_start(self, pid, tid, ea)
        """
        return _idaapi.DBG_Hooks_dbg_thread_start(self, *args)

    def dbg_thread_exit(self, *args):
        """
        dbg_thread_exit(self, pid, tid, ea, exit_code)
        """
        return _idaapi.DBG_Hooks_dbg_thread_exit(self, *args)

    def dbg_library_load(self, *args):
        """
        dbg_library_load(self, pid, tid, ea, name, base, size)
        """
        return _idaapi.DBG_Hooks_dbg_library_load(self, *args)

    def dbg_library_unload(self, *args):
        """
        dbg_library_unload(self, pid, tid, ea, libname)
        """
        return _idaapi.DBG_Hooks_dbg_library_unload(self, *args)

    def dbg_information(self, *args):
        """
        dbg_information(self, pid, tid, ea, info)
        """
        return _idaapi.DBG_Hooks_dbg_information(self, *args)

    def dbg_exception(self, *args):
        """
        dbg_exception(self, pid, tid, ea, code, can_cont, exc_ea, info) -> int
        """
        return _idaapi.DBG_Hooks_dbg_exception(self, *args)

    def dbg_suspend_process(self, *args):
        """
        dbg_suspend_process(self)
        """
        return _idaapi.DBG_Hooks_dbg_suspend_process(self, *args)

    def dbg_bpt(self, *args):
        """
        dbg_bpt(self, tid, breakpoint_ea) -> int
        """
        return _idaapi.DBG_Hooks_dbg_bpt(self, *args)

    def dbg_trace(self, *args):
        """
        dbg_trace(self, tid, ip) -> int
        """
        return _idaapi.DBG_Hooks_dbg_trace(self, *args)

    def dbg_request_error(self, *args):
        """
        dbg_request_error(self, failed_command, failed_dbg_notification)
        """
        return _idaapi.DBG_Hooks_dbg_request_error(self, *args)

    def dbg_step_into(self, *args):
        """
        dbg_step_into(self)
        """
        return _idaapi.DBG_Hooks_dbg_step_into(self, *args)

    def dbg_step_over(self, *args):
        """
        dbg_step_over(self)
        """
        return _idaapi.DBG_Hooks_dbg_step_over(self, *args)

    def dbg_run_to(self, *args):
        """
        dbg_run_to(self, pid, tid, ea)
        """
        return _idaapi.DBG_Hooks_dbg_run_to(self, *args)

    def dbg_step_until_ret(self, *args):
        """
        dbg_step_until_ret(self)
        """
        return _idaapi.DBG_Hooks_dbg_step_until_ret(self, *args)

    def __init__(self, *args):
        """
        __init__(self) -> DBG_Hooks
        """
        if self.__class__ == DBG_Hooks:
            _self = None
        else:
            _self = self
        this = _idaapi.new_DBG_Hooks(_self, *args)
        try: self.this.append(this)
        except: self.this = this
    def __disown__(self):
        self.this.disown()
        _idaapi.disown_DBG_Hooks(self)
        return weakref_proxy(self)
```