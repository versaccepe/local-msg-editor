id = "local-msg-editor"
name = "Local message editor"
description = ".edit to reply - edit message text \n.clsa - clear all edited messages"
author = "@shikaatux | @shikaatuxplugins"
version = "1.0.0"
icon = "exteraPlugins/0"
min_version = "11.12.0"

from typing import Any


from base_plugin import BasePlugin, MethodHook, HookResult, HookStrategy

from org.telegram.messenger import MessageObject
from org.telegram.ui.Cells import ChatMessageCell
from java.lang import Boolean
class LocalHook(MethodHook):
    def init(self, plugin):
        self.plugin = plugin

    def before_hooked_method(self, param):
        try:
            if param.args[0].getId() in self.plugin.need_edit.keys():
                param.args[0].applyNewText(self.plugin.need_edit[param.args[0].getId()])
                param.args[0].forceUpdate = True
        except Exception as e:
            self.plugin.log(f"Fail {e}")


class B(BasePlugin):
    def init(self):
        super().init()
        self.need_edit = {}
    def on_plugin_load(self) -> None:
        try:
            self.add_on_send_message_hook()
            mtd = ChatMessageCell.getClass().getDeclaredMethod("setMessageContent", MessageObject.getClass(), MessageObject.GroupedMessages.getClass(), Boolean.TYPE, Boolean.TYPE, Boolean.TYPE)
            self.hook = self.hook_method(mtd, LocalHook(self), priority=10)
        except Exception as e:
            self.log(f"Failed {e}")


    def on_send_message_hook(self, account: int, params: Any):
        try:
            params_splitted = params.message.split(maxsplit = 1)
            if params_splitted[0] == ".edit":
                self.need_edit[params.replyToMsg.getId()] = params_splitted[1]
                return HookResult(HookStrategy.CANCEL)
            if params_splitted[0] == ".clsa":
                self.need_edit = {}
                return HookResult(HookStrategy.CANCEL)
            return HookResult(HookStrategy.DEFAULT)
        except Exception as e:
            self.log(f"Failed {e}")
            return HookResult(HookStrategy.DEFAULT)
